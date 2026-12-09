# Remapeamento do Emissor Nacional (dezembro de 2026)

Relatório para os mantenedores do nfseai. Em dezembro de 2026 o portal mudou os formulários da emissão
completa, uma consulta da API interna, o formato da chave de acesso e a página de detalhe da nota. Com a
versão 0.1.1, `preparar`/`emitir` param com `PortalChangedError` já na primeira tela; e uma emissão que passe
fica como "incerta", porque a chave nova não é reconhecida.

As mudanças vêm em dois commits sobre a 0.1.1 (código e testes; este relatório) e seguem o roteiro de
`docs/remapeamento.md`.

## Como foi validado

- **Captura no navegador** (`tools/capture.py`) da emissão completa até a conferência, em dezembro de 2026, com uma
  empresa no cenário suportado (Simples ME/EPP, emitente = prestador, tomador CNPJ no Brasil com endereço, sem
  retenção, sem IBS/CBS). O corpo de cada POST que o cliente monta é igual, campo a campo e na ordem, ao da
  captura (`tests/fixtures/captured_posts.json` e `test_prepare_sends_exactly_what_the_browser_sent`). Na tela
  "Valores" a captura tem dois POSTs: o primeiro (HTTP 200, 54 campos) voltou com erro de validação porque a
  pergunta de retenção ficou sem resposta; o contrato usa o segundo (HTTP 302, 62 campos).
- **Ensaio completo** (`nfseai preparar`) no portal de produção: as três telas foram aceitas, a conferência
  bateu e o rascunho foi descartado.
- **Uma emissão real** (`nfseai emitir --confirm`), conferida pela listagem, pela página da nota e pelo DANFSe
  oficial baixado no portal.
- **Revisão independente** do diff contra a captura e o JavaScript do portal; as sugestões estão aplicadas
  (seção "Proteções novas").
- 158 testes passam, `ruff check` está limpo e `tools/check_release.py` responde ok. As fixtures foram regeneradas a partir das páginas novas e
  conferidas contra dados reais (nenhum restou).

## O que mudou no portal e o que foi ajustado

### 1. Tela "Pessoas" (`/DPS/Pessoas`)

| Mudança no portal | Valor no cenário suportado | Origem |
|---|---|---|
| Novo oculto `MotivoEmissao` + select desabilitado `MotivoEmissaoVisual` | `MotivoEmissao=''`; o select não é enviado | `ConfigurarMotivoEmissaoPorTipoEmitente()`: só preenche "1" quando o emitente é tomador ou intermediário |
| Novos ocultos `Prestador.TipoPessoa`, `Tomador.TipoPessoa`, `Intermediario.TipoPessoa` (`data-val-required`) | `Prestador`, `Tomador`, `Nenhum` | `AtualizarTipoPessoaPaineisPorTipoEmitente()` para TipoEmitente=1 |
| `PreencherInfoIBSCBS` agora é oculto + botões de opção, e o navegador envia os dois | `['0', '0']` | captura |
| `Tomador.LocalDomicilio` agora é botões de opção + oculto, e o navegador envia os dois | `['1', '0']` (o oculto fica em 0) | captura; o JS só muda o oculto quando o emitente é tomador/intermediário com IBS/CBS |
| A tela expõe `var dtAceiteIBSCBS = '01/01/2026'` e `var dtObrigatorioIBSCBS = '01/01/2027'` | o cliente recusa competências fora dessa janela | JS da tela: antes do aceite e a partir da obrigatoriedade a resposta de IBS/CBS é travada e o corpo muda |

Ordem nova: `DataCompetencia` antes de `PreencherInfoIBSCBS`, e `TipoEmitente, MotivoEmissao` antes de `SerieDPS`.

### 2. Tela "Serviço" (`/DPS/Servico`)

- **Novos campos enviados:** `ServicoPrestado.CodigoSituacaoTributaria` e
  `ServicoPrestado.CodigoClassificacaoTributaria` (CST e cClassTrib do IBS/CBS). Vão vazios: sem o grupo
  IBS/CBS (`hdfPreencherInfoIBSCBS=false`), a tela não os preenche nem os trava.
- **Também novos:** `ComercioExterior.NumeroFatura`, `ValorTotalFatura`, `NumeroDeclaracaoUnicaExportacao`,
  `NumeroDeclaracaoUnicaImportacao` e `NumeroContratoCambio` (vazios) e `Complemento.DocumentoReferenciaObrigatorio`
  (`False`).
- **Removidos:** `ComercioExterior.NumeroRE`, `ComercioExterior.NumeroDI` e `ComercioExterior.ValorServicoMoedaEstrangeira`.
- **No HTML, mas não enviados:** `Evento.CodigoMunicipioEvento` e `Imoveis.CodigoMunicipio`.

### 3. Tela "Valores" (`/DPS/Tributacao`)

- **Dedução/redução virou ajuste da base de cálculo:** saíram `ISSQN.HaDeducaoReducao` e `DeducaoReducao.*` e
  entraram `ISSQN.HaAjusteValorBC` (`0`) e `ValoresAjusteBC.ValorMonetario`, `ValorPercentual`, `ValorCalculado`
  e `VAjusteBCIBSCBSComEx`.
- **Saiu** `Valores.ValorRecebidoIntermediario`.
- **Ocultos novos ou com valor novo:** `ValorTributos.ExigeGrupoIbsCbs=NAO` e `ISSQN.EhImportacao=False` (novos);
  `ExigeGrupoTributacaoRegular`, `PermiteDiferimento` e `PossibilidadeCreditoPresumido`, que eram vazios e agora
  vêm `NAO`.
- **Campos enviados duas vezes (oculto + botão de opção):** `ISSQN.HaSuspensao` e `ISSQN.HaBeneficioMunicipal`,
  ambos `['NAO', '0']`.
- **No HTML, mas não enviado:** `ValoresAjusteBC.InformarDocumento`.

### 4. API `/api/emissaodps/VerificarIncidencia`

Sem os parâmetros novos, responde **HTTP 404**. O navegador agora envia:

```
cMunEmi, cMunTom, cMunDest(''), cMunPre, cTribNac, cTribMun(''), dtCompet, cEhOptanteMei, inscTom(CNPJ formatado), inscDest('')
```

`Consultas.verificar_incidencia` recebeu `inscricao_tomador` (lido de `hdfInscricaoTomador`). O formato da
resposta não mudou.

### 5. Chave de acesso alfanumérica

A página de sucesso, a listagem de emitidas e a página da nota passaram a trazer chaves com letras no código
aleatório. Exemplo fictício: `4199999 2 2 11222333000181 0000000000001 2507 48271KQ7M 3`.

Com `CHAVE_RE = \d{50}`, a emissão fica como **incerta** (a nota é gerada, mas a chave não é localizada) e
`emitidas` volta vazia, mesmo com `total: 1`. A expressão nova segue a estrutura da chave e já aceita a
inscrição alfanumérica:

```python
CHAVE_RE = re.compile(r'(?<![0-9A-Za-z])(\d{9}[0-9A-Z]{14}\d{17}[0-9A-Z]{10})(?![0-9A-Za-z])')
```

O mesmo vale para `ACCESS_KEY` em `tools/build_fixtures.py` e para a verificação de chaves das fixtures em
`tools/check_release.py`. As chaves antigas, só com dígitos, continuam aceitas. O dígito verificador também aceita
letra, por precaução, embora até agora só tenhamos visto dígitos.

### 6. Página de detalhe da nota (`/Notas/Visualizar/Index/<chave>`)

Os painéis foram renomeados e reorganizados:

| Antes | Agora |
|---|---|
| Identificação da NFS-e (chave, data de geração) | Informações da NFS-e (chave, número, situação, data de geração...) |
| Identificação do DPS | Informações da DPS |
| Emitente | Prestador/Fornecedor |
| Tomador | Tomador/Adquirente |
| Tributação Municipal (Valor do Serviço...) | ISSQN (inclui "Total Ajustes BC ISSQN") |
| Outras Informações (Situação da NFS-e) | dentro de "Informações da NFS-e" (rótulo "Situação") |
| Tributação Federal | Outros Tributos |
| (novo) | Valores totais da NFS-e |

`parse_nota_detalhe` e `NotaDetalhe` aceitam os dois leiautes (`NotaDetalhe._campo_em`). **Ainda não vimos** o
painel de cancelamento (`SECAO_CANCELAMENTO`) no leiaute novo.

### 7. O que não mudou

- A conferência (`/DPS/EmitirNFSe`) tem a mesma estrutura: `btnProsseguir value="DPS"` e os mesmos ocultos.
- O botão "Emitir" continua fazendo `GET DPS/NFSe/Index?idr=...` (`Scripts/AssinaturaNFSe`), sem captcha. O
  script do hCaptcha é carregado em todas as telas, mas só é usado no download do XML e do DANFSe.

## Proteções novas no cliente

- **`_build` com campos repetidos:** um campo que o navegador envia mais de uma vez recebe uma lista com um valor
  por ocorrência. Falta ou sobra de valores gera `PortalChangedError`.
- **`REPEATED_FIELDS` em `contracts.py`:** o padrão de cada campo repetido no HTML ao vivo (`hidden`/`radio` e a
  ordem entre eles) é conferido. A checagem por conjunto de nomes não percebe se o portal tirar o oculto ou
  inverter a ordem, e o ASP.NET usa o primeiro valor recebido.
- **Janela do IBS/CBS:** o cliente lê `dtAceiteIBSCBS` e `dtObrigatorioIBSCBS` da tela Pessoas e recusa
  (`UnsupportedScenario`) competências antes do aceite ou a partir da obrigatoriedade. Se uma das variáveis
  sumir, para com `PortalChangedError`. A partir de 01/01/2027 o JS força `PreencherInfoIBSCBS=1`, e o cenário
  mapeado deixa de valer.
- **`_expect_selected`:** recusa a tela "Valores" quando ela vier com outra opção marcada ou selecionada do que
  a que o cliente envia (tributação do ISSQN, regime especial, suspensão, retenção, benefício municipal e
  ajuste de BC).
- **`_expect_hidden`:** passou a conferir os novos ocultos de cenário (`ExigeGrupoIbsCbs`, `EhImportacao`,
  `DocumentoReferenciaObrigatorio` etc.).

## Pendências conhecidas

1. **IBS/CBS a partir de 01/01/2027:** o grupo precisa ser mapeado (nova captura). Até lá, o cliente recusa
   essas competências antes de enviar qualquer dado.
2. **Tomador CPF e tomador CNPJ sem endereço:** não foram recapturados. O corpo `pessoas_pf` das fixtures
   foi derivado da captura com CNPJ, aplicando as diferenças da captura anterior.
3. **Cancelamento:** não foi testado no portal novo. `NotaDetalhe.cancelada` depende do painel de cancelamento da
   página da nota; se ele também foi renomeado, um cancelamento aceito pelo portal apareceria como não confirmado.
4. **Página da nota:** o leiaute novo é testado com HTML montado no teste; uma `nota.html` do leiaute novo gerada
   pelo `build_fixtures` seria mais robusta.

## Arquivos alterados

`src/nfseai/contracts.py`, `src/nfseai/client.py`, `src/nfseai/parsing.py`, `src/nfseai/models.py`,
`src/nfseai/cli.py`, `tools/build_fixtures.py` (guarda as datas do IBS/CBS no `form-step1.html` e usa a
chave nova), `tools/check_release.py`, `docs/api-map.md`, `README.md`, `tests/fixtures/{form-step1,form-step2,form-step3}.html`, `tests/fixtures/captured_posts.json`,
`tests/test_emission.py`, `tests/test_parsing.py` e `CHANGELOG.md`.
