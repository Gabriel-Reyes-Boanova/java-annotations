# Gerando planilhas Excel com Apache POI no Java e no Spring

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Apache POI](https://img.shields.io/badge/Apache%20POI-6.0-red)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Material de estudo e consulta. Cobre **criar**, **formatar**, **exportar em volume**, **ler/importar** e **testar** planilhas `.xlsx`, sempre com o Spring Boot em volta. Para gerar documentos **PDF**, veja o [.md de PDF](./spring-pdf.md).

## Sumário

- [O que é o Apache POI](#o-que-é-o-apache-poi)
- [Dependências](#dependências)
- [O modelo: Workbook, Sheet, Row e Cell](#o-modelo-workbook-sheet-row-e-cell)
- [Primeiro exemplo](#primeiro-exemplo)
- [Estilos, fontes e formatos](#estilos-fontes-e-formatos)
- [Exemplo real: planilha de pedidos](#exemplo-real-planilha-de-pedidos)
- [Recursos do Excel](#recursos-do-excel)
- [Arquivos grandes: SXSSFWorkbook](#arquivos-grandes-sxssfworkbook)
- [Exportador genérico reutilizável](#exportador-genérico-reutilizável)
- [Entregando o arquivo no Spring (Controller)](#entregando-o-arquivo-no-spring-controller)
- [Lendo e importando planilhas](#lendo-e-importando-planilhas)
- [Preenchendo um modelo pronto](#preenchendo-um-modelo-pronto)
- [Testando](#testando)
- [Produção: segurança e desempenho](#produção-segurança-e-desempenho)
- [Boas práticas](#boas-práticas)
- [Erros comuns](#erros-comuns)
- [Referências](#referências)

---

## O que é o Apache POI

O **Apache POI** é a biblioteca Java padrão para ler e escrever arquivos do Microsoft Office. Para planilhas, é a escolha mais usada no mercado, com licença **Apache 2.0**.

### Os "sabores" para planilhas

| Componente | Formato | Característica |
|---|---|---|
| **HSSF** | `.xls` (Excel 97-2003) | Formato antigo. Limite de **65.536 linhas** e 256 colunas |
| **XSSF** | `.xlsx` (Excel 2007+) | Formato atual. Até **1.048.576 linhas** e 16.384 colunas. Tudo na memória |
| **SXSSF** | `.xlsx` | Versão de **escrita em streaming** do XSSF: mantém só uma janela de linhas na memória |
| **XSSF Event API** (`XSSFReader`) | `.xlsx` | Leitura em streaming para arquivos enormes (nível mais baixo) |

Todos implementam as mesmas interfaces do pacote `org.apache.poi.ss.usermodel` (`Workbook`, `Sheet`, `Row`, `Cell`...). Por isso, **programe contra as interfaces**, e troque `XSSFWorkbook` por `SXSSFWorkbook` quando o volume pedir, sem reescrever o código.

```java
Workbook wb = new XSSFWorkbook();      // ✅ declare como interface
XSSFWorkbook wb = new XSSFWorkbook();  // ⚠️ amarra o código ao XSSF
```

### Quando usar POI (e quando não)

| Necessidade | Escolha |
|---|---|
| Planilha formatada, com fórmulas, estilos, validações | **Apache POI** |
| Dados simples, sem formatação, para importar em outro sistema | **CSV** (mais leve e simples) |
| Relatório com layout, grupos e subtotais, em vários formatos | **JasperReports** (que exporta XLSX) |
| Exportar milhões de linhas | **SXSSF** (ou CSV) |

> [!NOTE]
> Se o usuário só vai **abrir e olhar** os dados, `.xlsx` formatado é o ideal. Se outro **sistema** vai consumir, prefira CSV ou JSON/API. Planilha não é formato de integração.

---

## Dependências

```xml
<properties>
    <poi.version>6.0.0</poi.version>
</properties>

<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>      <!-- .xlsx. Traz o poi (e o .xls) junto -->
    <version>${poi.version}</version>
</dependency>
```

Só o `poi-ooxml` basta: ele puxa o `poi` (núcleo, `.xls`) e o `poi-ooxml-lite` (esquemas XML) por transitividade.

### Qual versão

| Versão | Java mínimo | Observação |
|---|---|---|
| **6.0.x** | **17** | Atual. Removeu métodos antigos e mudou o `DataFormatter` (usa o valor em cache de células com fórmula por padrão) |
| 5.5.x | 8 | Última linha compatível com Java 8 a 16 |

> [!IMPORTANT]
> O Spring Boot **não gerencia a versão do POI** no BOM dele, então você declara a versão. E o POI traz dependências próprias (`commons-io`, `commons-compress`, `commons-codec`, `log4j-api`...). Algumas delas o Spring Boot **gerencia** (como o `commons-codec`), e se o BOM forçar uma versão mais antiga do que o POI espera, pode surgir `NoSuchMethodError`. Rode `mvn dependency:tree` e, se necessário, sobrescreva a versão pela propriedade do Boot.

### Log

O POI usa a API do **Log4j 2** (`log4j-api`) para logar. O Spring Boot, com o starter de logging padrão, já tem a ponte `log4j-to-slf4j`, então os logs do POI saem junto com os da aplicação, sem configuração extra.

---

## O modelo: Workbook, Sheet, Row e Cell

```
Workbook  (o arquivo .xlsx inteiro)
 └── Sheet  (uma aba)
      └── Row  (uma linha)
           └── Cell  (uma célula)
```

| Interface | Papel | Como obter |
|---|---|---|
| `Workbook` | O arquivo | `new XSSFWorkbook()` |
| `Sheet` | Uma aba | `workbook.createSheet("Nome")` |
| `Row` | Uma linha | `sheet.createRow(0)` |
| `Cell` | Uma célula | `row.createCell(0)` |
| `CellStyle` | Formatação (cor, borda, formato numérico) | `workbook.createCellStyle()` |
| `Font` | Fonte | `workbook.createFont()` |
| `DataFormat` | Formato de número/data | `workbook.createDataFormat()` |

> [!IMPORTANT]
> Os índices são **zero-based**: a linha `0` é a **linha 1** do Excel, e a coluna `0` é a coluna **A**. Esse é o motivo de quase todo "erro por um" ao montar fórmulas.

Regras do nome de uma aba: até **31 caracteres** e sem os caracteres `[ ] : * ? / \`.

---

## Primeiro exemplo

```java
import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.Workbook;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileOutputStream;
import java.io.IOException;

public class PrimeiraPlanilha {

    public static void main(String[] args) throws IOException {
        try (Workbook workbook = new XSSFWorkbook();                       // fecha e libera recursos no fim
             FileOutputStream out = new FileOutputStream("primeira.xlsx")) {

            Sheet aba = workbook.createSheet("Clientes");                  // cria a aba

            Row cabecalho = aba.createRow(0);                              // linha 1 do Excel
            cabecalho.createCell(0).setCellValue("Nome");                  // A1
            cabecalho.createCell(1).setCellValue("Idade");                 // B1

            Row linha = aba.createRow(1);                                  // linha 2 do Excel
            linha.createCell(0).setCellValue("Ana");                       // A2
            linha.createCell(1).setCellValue(30);                          // B2 (número, não texto)

            workbook.write(out);                                           // grava o arquivo
        }
    }
}
```

> [!WARNING]
> **Sempre feche o `Workbook`** (use `try-with-resources`). Ele pode manter arquivos temporários e recursos abertos. No `SXSSFWorkbook`, o `close()` também apaga os arquivos temporários.

### Tipos de valor da célula

| Você quer gravar | Use | Observação |
|---|---|---|
| Texto | `setCellValue(String)` | |
| Número | `setCellValue(double)` | `int`, `long` e `float` convertem sozinhos |
| Dinheiro (`BigDecimal`) | `setCellValue(bd.doubleValue())` | Excel guarda `double`: ele **não** tem precisão decimal exata |
| Data | `setCellValue(LocalDate)` / `LocalDateTime` | **Precisa de um estilo de data**, senão aparece um número (ex.: `46000`) |
| Booleano | `setCellValue(boolean)` | |
| Fórmula | `setCellFormula("SUM(B2:B10)")` | Sem o `=` na frente |
| Vazio | `setBlank()` | |

> [!TIP]
> **Número como número, nunca como texto.** Gravar `"150.00"` como `String` impede somas, ordenação e filtros no Excel (e aparece o triângulo verde de erro). Use `setCellValue(double)` e controle a **aparência** com o formato da célula.

---

## Estilos, fontes e formatos

### A regra de ouro: crie os estilos uma vez

Um arquivo `.xlsx` tem um limite de **cerca de 64.000 estilos**. Cada `createCellStyle()` consome um. Criar estilo **dentro do laço de linhas** é o erro número 1 de quem usa POI:

```java
// ❌ ERRADO: um estilo novo por célula. Estoura o limite e deixa o arquivo gigante
for (Pedido p : pedidos) {
    CellStyle estilo = wb.createCellStyle();
    ...
}

// ✅ CERTO: cria os estilos uma vez, no início, e REUTILIZA
CellStyle estiloMoeda = wb.createCellStyle();
for (Pedido p : pedidos) {
    cell.setCellStyle(estiloMoeda);
}
```

### Um conjunto de estilos reutilizável

```java
public record Estilos(CellStyle cabecalho, CellStyle texto, CellStyle inteiro,
                      CellStyle moeda, CellStyle data, CellStyle percentual) {

    public static Estilos criar(Workbook wb) {
        DataFormat formato = wb.createDataFormat();

        // Fonte do cabeçalho (branca, em negrito)
        Font fonteCabecalho = wb.createFont();
        fonteCabecalho.setBold(true);
        fonteCabecalho.setColor(IndexedColors.WHITE.getIndex());

        CellStyle cabecalho = wb.createCellStyle();
        cabecalho.setFont(fonteCabecalho);
        cabecalho.setFillForegroundColor(IndexedColors.DARK_BLUE.getIndex());   // cor de fundo
        cabecalho.setFillPattern(FillPatternType.SOLID_FOREGROUND);             // sem isto a cor não aparece
        cabecalho.setAlignment(HorizontalAlignment.CENTER);
        cabecalho.setVerticalAlignment(VerticalAlignment.CENTER);
        cabecalho.setBorderBottom(BorderStyle.THIN);

        CellStyle texto = wb.createCellStyle();
        texto.setVerticalAlignment(VerticalAlignment.CENTER);

        CellStyle inteiro = wb.createCellStyle();
        inteiro.setDataFormat(formato.getFormat("#,##0"));

        CellStyle moeda = wb.createCellStyle();
        moeda.setDataFormat(formato.getFormat("\"R$\" #,##0.00"));     // exibição em Real

        CellStyle data = wb.createCellStyle();
        data.setDataFormat(formato.getFormat("dd/mm/yyyy"));

        CellStyle percentual = wb.createCellStyle();
        percentual.setDataFormat(formato.getFormat("0.00%"));

        return new Estilos(cabecalho, texto, inteiro, moeda, data, percentual);
    }
}
```

Imports de `org.apache.poi.ss.usermodel`: `CellStyle`, `DataFormat`, `Font`, `FillPatternType`, `HorizontalAlignment`, `VerticalAlignment`, `BorderStyle`, `IndexedColors`.

| Ponto | Explicação |
|---|---|
| `setFillPattern(SOLID_FOREGROUND)` | A cor de fundo só aparece com o padrão sólido. Esquecer essa linha é o motivo clássico de "a cor não pegou" |
| Formato `#,##0.00` | Os formatos são **neutros de idioma**: o Excel exibe `1.234,50` ou `1,234.50` conforme a configuração regional do computador do usuário |
| `\"R$\" #,##0.00` | O `R$` entre aspas é texto literal no formato |
| Cor personalizada | Com `XSSFCellStyle`, use `setFillForegroundColor(new XSSFColor(new byte[]{...}, null))` para RGB livre |

---

## Exemplo real: planilha de pedidos

Domínio:

```java
public record ItemPedido(String produto, int quantidade, BigDecimal precoUnitario) {
    public BigDecimal subtotal() {
        return precoUnitario.multiply(BigDecimal.valueOf(quantidade));
    }
}

public record Pedido(Long id, String cliente, LocalDate data, String status, List<ItemPedido> itens) {
    public BigDecimal total() {
        return itens.stream().map(ItemPedido::subtotal).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

Serviço:

```java
@Service
public class PedidoExcelService {

    private static final String[] COLUNAS = {"Nº", "Cliente", "Data", "Status", "Total"};

    public byte[] gerar(List<Pedido> pedidos) {
        try (Workbook wb = new XSSFWorkbook();
             ByteArrayOutputStream out = new ByteArrayOutputStream()) {

            Sheet aba = wb.createSheet("Pedidos");
            Estilos estilos = Estilos.criar(wb);                           // estilos criados UMA vez

            // 1) Cabeçalho
            Row cabecalho = aba.createRow(0);
            cabecalho.setHeightInPoints(22);
            for (int i = 0; i < COLUNAS.length; i++) {
                Cell cel = cabecalho.createCell(i);
                cel.setCellValue(COLUNAS[i]);
                cel.setCellStyle(estilos.cabecalho());
            }

            // 2) Dados (a partir da linha de índice 1 = linha 2 do Excel)
            int indice = 1;
            for (Pedido p : pedidos) {
                Row linha = aba.createRow(indice++);

                Cell id = linha.createCell(0);
                id.setCellValue(p.id());
                id.setCellStyle(estilos.inteiro());

                Cell cliente = linha.createCell(1);
                cliente.setCellValue(p.cliente());
                cliente.setCellStyle(estilos.texto());

                Cell data = linha.createCell(2);
                data.setCellValue(p.data());                                // LocalDate
                data.setCellStyle(estilos.data());                          // sem estilo, viraria número

                Cell status = linha.createCell(3);
                status.setCellValue(p.status());
                status.setCellStyle(estilos.texto());

                Cell total = linha.createCell(4);
                total.setCellValue(p.total().doubleValue());
                total.setCellStyle(estilos.moeda());
            }

            // 3) Linha de total com FÓRMULA (índice 'indice' = próxima linha livre)
            Row linhaTotal = aba.createRow(indice);
            Cell rotulo = linhaTotal.createCell(3);
            rotulo.setCellValue("Total geral");
            rotulo.setCellStyle(estilos.cabecalho());

            Cell soma = linhaTotal.createCell(4);
            // Dados vão da linha 2 do Excel até a linha 'indice' (zero-based 'indice - 1' + 1)
            soma.setCellFormula("SUM(E2:E" + indice + ")");
            soma.setCellStyle(estilos.moeda());

            // 4) Acabamento
            aba.createFreezePane(0, 1);                                     // congela o cabeçalho
            aba.setAutoFilter(new CellRangeAddress(0, indice - 1, 0, COLUNAS.length - 1));
            int[] larguras = {8, 32, 14, 16, 18};                           // em caracteres
            for (int i = 0; i < larguras.length; i++) {
                aba.setColumnWidth(i, larguras[i] * 256);                   // a unidade é 1/256 de caractere
            }

            wb.write(out);
            return out.toByteArray();

        } catch (IOException e) {
            throw new ExcelGenerationException("Falha ao gerar a planilha de pedidos", e);
        }
    }
}
```

```java
public class ExcelGenerationException extends RuntimeException {
    public ExcelGenerationException(String mensagem, Throwable causa) {
        super(mensagem, causa);
    }
}
```

**Pontos que merecem atenção:**

- **Fórmula e índices.** Com 3 pedidos, os dados ocupam as linhas **2, 3 e 4** do Excel (índices 1, 2 e 3) e `indice` termina valendo `4`. Por isso `SUM(E2:E4)` é construído como `"SUM(E2:E" + indice + ")"`. Conferir isso com cuidado evita fórmulas que somam uma linha a mais ou a menos.
- **O POI não calcula fórmulas ao gravar.** Ele escreve a fórmula e o Excel a calcula **ao abrir**. Se um outro programa (ou o `getNumericCellValue()`) precisar do valor, use o `FormulaEvaluator` (abaixo).
- `setColumnWidth` recebe **1/256 de caractere**, por isso a multiplicação por 256.
- `setCellValue(LocalDate)` existe nas versões atuais, e a data só aparece corretamente com o estilo `dd/mm/yyyy`.

---

## Recursos do Excel

### Mesclar células (título)

```java
Row titulo = aba.createRow(0);
Cell cel = titulo.createCell(0);
cel.setCellValue("Relatório de Pedidos");
aba.addMergedRegion(new CellRangeAddress(0, 0, 0, 4));   // linha inicial, linha final, coluna inicial, coluna final
```

Dados mesclados dificultam filtro e ordenação. Use só em títulos, nunca na área de dados.

### Congelar painéis e filtro automático

```java
aba.createFreezePane(0, 1);                                     // (colunas, linhas) congeladas: 1 linha de cabeçalho
aba.createFreezePane(2, 1);                                     // congela também as 2 primeiras colunas
aba.setAutoFilter(new CellRangeAddress(0, ultimaLinha, 0, ultimaColuna));
```

### Fórmulas e o avaliador

```java
cel.setCellFormula("SUM(B2:B10)");

// Se você precisa do RESULTADO dentro do Java:
FormulaEvaluator avaliador = wb.getCreationHelper().createFormulaEvaluator();
CellValue resultado = avaliador.evaluate(cel);
double valor = resultado.getNumberValue();

// Ou: manda o Excel recalcular tudo ao abrir o arquivo
wb.setForceFormulaRecalculation(true);
```

### Formatação condicional (negativos em vermelho)

```java
SheetConditionalFormatting formatacao = aba.getSheetConditionalFormatting();

ConditionalFormattingRule regra = formatacao.createConditionalFormattingRule(ComparisonOperator.LT, "0");
FontFormatting fonte = regra.createFontFormatting();
fonte.setFontColorIndex(IndexedColors.RED.getIndex());

formatacao.addConditionalFormatting(
        new CellRangeAddress[]{CellRangeAddress.valueOf("E2:E1000")}, regra);
```

### Validação de dados (lista suspensa)

```java
DataValidationHelper helper = aba.getDataValidationHelper();

DataValidationConstraint lista =
        helper.createExplicitListConstraint(new String[]{"ABERTO", "PAGO", "CANCELADO"});

CellRangeAddressList area = new CellRangeAddressList(1, 1000, 3, 3);    // linhas 2 a 1001, coluna D
DataValidation validacao = helper.createValidation(lista, area);
validacao.setShowErrorBox(true);                                         // bloqueia valores fora da lista
validacao.createErrorBox("Status inválido", "Escolha um dos valores da lista.");
aba.addValidationData(validacao);
```

### Outros recursos

| Recurso | Como |
|---|---|
| **Hiperlink** | `wb.getCreationHelper().createHyperlink(HyperlinkType.URL)` + `cell.setHyperlink(link)` |
| **Imagem (logo)** | `wb.addPicture(bytes, Workbook.PICTURE_TYPE_PNG)` + `Drawing.createPicture(anchor, indice)` |
| **Largura automática** | `aba.autoSizeColumn(i)`: depende de **fontes do sistema** (veja [Erros comuns](#erros-comuns)) e é lento em planilha grande |
| **Proteção** | `aba.protectSheet("senha")` |
| **Impressão** | `aba.getPrintSetup().setLandscape(true)`, `aba.setFitToPage(true)` |
| **Tabelas do Excel** | `XSSFSheet.createTable(...)` (só XSSF) |
| **Gráficos** | API `XDDF` (`XSSFDrawing.createChart`). Funciona, mas é verbosa |
| **Várias abas** | Chame `createSheet` mais de uma vez |

---

## Arquivos grandes: SXSSFWorkbook

### O problema do XSSF

O `XSSFWorkbook` mantém **todo o arquivo na memória** como objetos. Como regra de bolso, ele consome algo entre 10 e 20 vezes o tamanho do arquivo final. Uma planilha com 200 mil linhas e 15 colunas pode levar **centenas de MB** de heap.

### A solução: janela deslizante

O `SXSSFWorkbook` mantém na memória apenas as **últimas N linhas** (a janela). Ao passar do limite, as linhas mais antigas são **gravadas em arquivo temporário** e liberadas.

```java
try (SXSSFWorkbook wb = new SXSSFWorkbook(100)) {       // 100 linhas em memória por vez
    Sheet aba = wb.createSheet("Dados");
    ...
    wb.write(out);
}                                                        // close() apaga os temporários
```

### Comparativo

| | `XSSFWorkbook` | `SXSSFWorkbook` |
|---|---|---|
| Memória | Alta | **Baixa e constante** |
| Voltar a uma linha antiga | ✅ | ❌ (linhas já gravadas saem da memória) |
| Ler arquivo existente | ✅ | ❌ (só escrita; para ler, abra com XSSF ou use streaming de leitura) |
| `autoSizeColumn` | ✅ | ⚠️ Só com `trackColumnForAutoSizing` e é lento |
| Largura, estilos, fórmulas | ✅ | ✅ |
| Ideal para | Planilhas pequenas/médias e ricas em recursos | **Exportações grandes** |

> [!IMPORTANT]
> Com o `SXSSF` **defina as larguras de coluna fixas** e crie todos os estilos **antes** de escrever as linhas. Evite `autoSizeColumn` em arquivo grande: para medir, o POI precisa ter as células em memória.

### Alimentando com paginação do banco

Não carregue 500 mil registros em uma `List`. Leia **por páginas** e escreva conforme avança:

```java
public void exportar(OutputStream saida) throws IOException {
    try (SXSSFWorkbook wb = new SXSSFWorkbook(200)) {
        Sheet aba = wb.createSheet("Pedidos");
        Estilos estilos = Estilos.criar(wb);
        escreverCabecalho(aba, estilos);

        int linhaAtual = 1;
        int pagina = 0;
        Slice<PedidoResumo> fatia;

        do {
            fatia = pedidoRepository.listarResumos(PageRequest.of(pagina++, 1_000, Sort.by("id")));
            for (PedidoResumo p : fatia) {
                escreverLinha(aba.createRow(linhaAtual++), p, estilos);
            }
        } while (fatia.hasNext());                      // Slice não executa o COUNT, é mais barato que Page

        wb.write(saida);
    }
}
```

| Detalhe | Por quê |
|---|---|
| `Slice` em vez de `Page` | Não executa o `SELECT COUNT(*)` a cada página |
| Projeção (`PedidoResumo`) | Traz só as colunas necessárias, não a entidade completa |
| `Sort.by("id")` | Paginação sem ordenação estável pode repetir ou pular linhas |
| Página de ~1.000 | Equilíbrio entre quantidade de consultas e memória |

---

## Exportador genérico reutilizável

Em vez de reescrever o laço para cada tela, descreva as **colunas** uma vez e reaproveite o código:

```java
public enum Formato { TEXTO, INTEIRO, MOEDA, DATA, PERCENTUAL }

public record Coluna<T>(String titulo, Function<T, Object> valor, int largura, Formato formato) {}
```

```java
@Component
public class ExcelExporter {

    public <T> void exportar(String nomeAba, List<Coluna<T>> colunas, Iterable<T> linhas, OutputStream saida)
            throws IOException {

        try (SXSSFWorkbook wb = new SXSSFWorkbook(200)) {
            Sheet aba = wb.createSheet(nomeAba);
            Estilos estilos = Estilos.criar(wb);

            // Cabeçalho
            Row cabecalho = aba.createRow(0);
            for (int c = 0; c < colunas.size(); c++) {
                Cell cel = cabecalho.createCell(c);
                cel.setCellValue(colunas.get(c).titulo());
                cel.setCellStyle(estilos.cabecalho());
                aba.setColumnWidth(c, colunas.get(c).largura() * 256);
            }

            // Dados
            int r = 1;
            for (T item : linhas) {
                Row linha = aba.createRow(r++);
                for (int c = 0; c < colunas.size(); c++) {
                    Coluna<T> coluna = colunas.get(c);
                    Cell cel = linha.createCell(c);
                    preencher(cel, coluna.valor().apply(item));
                    cel.setCellStyle(estiloPara(coluna.formato(), estilos));
                }
            }

            aba.createFreezePane(0, 1);
            wb.write(saida);
        }
    }

    private void preencher(Cell cel, Object valor) {
        switch (valor) {
            case null            -> cel.setBlank();
            case String s        -> cel.setCellValue(s);
            case Integer i       -> cel.setCellValue(i);
            case Long l          -> cel.setCellValue(l);
            case Double d        -> cel.setCellValue(d);
            case BigDecimal bd   -> cel.setCellValue(bd.doubleValue());
            case Boolean b       -> cel.setCellValue(b);
            case LocalDate ld    -> cel.setCellValue(ld);
            case LocalDateTime t -> cel.setCellValue(t);
            default              -> cel.setCellValue(valor.toString());
        }
    }

    private CellStyle estiloPara(Formato formato, Estilos estilos) {
        return switch (formato) {
            case TEXTO      -> estilos.texto();
            case INTEIRO    -> estilos.inteiro();
            case MOEDA      -> estilos.moeda();
            case DATA       -> estilos.data();
            case PERCENTUAL -> estilos.percentual();
        };
    }
}
```

Uso: o **mesmo exportador** atende qualquer tela.

```java
List<Coluna<Pedido>> colunas = List.of(
        new Coluna<>("Nº",      Pedido::id,      8,  Formato.INTEIRO),
        new Coluna<>("Cliente", Pedido::cliente, 32, Formato.TEXTO),
        new Coluna<>("Data",    Pedido::data,    14, Formato.DATA),
        new Coluna<>("Total",   Pedido::total,   18, Formato.MOEDA));

exporter.exportar("Pedidos", colunas, pedidos, saida);
```

> [!NOTE]
> O `switch` com `case null` e padrões de tipo exige **Java 21**. No Java 17, troque por uma cadeia de `if (valor instanceof String s) ...`.

---

## Entregando o arquivo no Spring (Controller)

```java
@RestController
@RequestMapping("/pedidos")
public class PedidoExcelController {

    private static final MediaType XLSX =
            MediaType.parseMediaType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");

    private final PedidoService pedidoService;
    private final PedidoExcelService excelService;

    public PedidoExcelController(PedidoService pedidoService, PedidoExcelService excelService) {
        this.pedidoService = pedidoService;
        this.excelService = excelService;
    }

    @GetMapping("/exportar")
    public ResponseEntity<byte[]> exportar() {
        byte[] arquivo = excelService.gerar(pedidoService.listarTodos());

        ContentDisposition disposicao = ContentDisposition.attachment()
                .filename("pedidos-" + LocalDate.now() + ".xlsx", StandardCharsets.UTF_8)
                .build();

        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, disposicao.toString())
                .header(HttpHeaders.CACHE_CONTROL, "no-store")
                .contentType(XLSX)
                .contentLength(arquivo.length)
                .body(arquivo);
    }
}
```

O **Content-Type do `.xlsx`** é `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`. Já o `.xls` antigo usa `application/vnd.ms-excel`. Um tipo errado faz o navegador salvar com extensão errada ou abrir como texto.

### Exportação grande: escrevendo direto na resposta

```java
@GetMapping("/exportar-completo")
public ResponseEntity<StreamingResponseBody> exportarCompleto() {
    StreamingResponseBody corpo = saida -> pedidoExportService.exportar(saida);   // o SXSSF escreve direto

    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION,
                    ContentDisposition.attachment().filename("pedidos-completo.xlsx").build().toString())
            .contentType(XLSX)
            .body(corpo);
}
```

> [!WARNING]
> O SXSSF economiza **memória**, mas o `.xlsx` é um ZIP e só é finalizado no `write()`. Então o usuário **não** vê o download começar progressivamente: ele espera o arquivo ser montado. Para exportações de minutos, gere de forma **assíncrona** (job + armazenamento + link para baixar). Também aumente, se necessário, `spring.mvc.async.request-timeout`.
> E, depois que a resposta começa, não dá para trocar o status HTTP: valide filtros e permissões **antes** de iniciar o streaming.

---

## Lendo e importando planilhas

### Endpoint de upload

```java
@PostMapping(value = "/importar", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public ResultadoImportacao importar(@RequestParam("arquivo") MultipartFile arquivo) throws IOException {
    String nome = Objects.requireNonNullElse(arquivo.getOriginalFilename(), "");
    if (arquivo.isEmpty() || !nome.toLowerCase().endsWith(".xlsx")) {
        throw new ArquivoInvalidoException("Envie um arquivo .xlsx");
    }
    return importService.importar(arquivo.getInputStream());
}
```

Limite o tamanho no `application.yml` (protege a aplicação de uploads gigantes):

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 10MB
```

### Lendo as linhas

```java
public record ProdutoImportado(String nome, BigDecimal preco, LocalDate validade) {}

public record ResultadoImportacao(List<ProdutoImportado> importados, List<String> erros) {}

@Service
public class ProdutoImportService {

    public ResultadoImportacao importar(InputStream entrada) throws IOException {
        List<ProdutoImportado> ok = new ArrayList<>();
        List<String> erros = new ArrayList<>();
        DataFormatter formatador = new DataFormatter(Locale.of("pt", "BR"));    // devolve o texto como o Excel mostra

        try (Workbook wb = WorkbookFactory.create(entrada)) {                    // detecta .xls ou .xlsx sozinho
            Sheet aba = wb.getSheetAt(0);

            for (Row linha : aba) {
                if (linha.getRowNum() == 0) continue;                            // pula o cabeçalho
                if (linhaVazia(linha, formatador)) continue;

                int numeroExcel = linha.getRowNum() + 1;                         // número como o usuário vê
                try {
                    String nome = formatador.formatCellValue(linha.getCell(0)).trim();
                    BigDecimal preco = lerDecimal(linha.getCell(1));
                    LocalDate validade = lerData(linha.getCell(2));

                    if (nome.isBlank())  throw new IllegalArgumentException("nome vazio");
                    if (preco == null)   throw new IllegalArgumentException("preço inválido");

                    ok.add(new ProdutoImportado(nome, preco, validade));
                } catch (RuntimeException e) {
                    erros.add("Linha " + numeroExcel + ": " + e.getMessage());   // acumula, não aborta tudo
                }
            }
        }
        return new ResultadoImportacao(ok, erros);
    }

    private BigDecimal lerDecimal(Cell cel) {
        if (cel == null) return null;
        return switch (cel.getCellType()) {
            case NUMERIC -> BigDecimal.valueOf(cel.getNumericCellValue());
            case STRING  -> {                                                    // "1.234,50" digitado como texto
                String t = cel.getStringCellValue().trim().replace(".", "").replace(",", ".");
                yield t.isEmpty() ? null : new BigDecimal(t);
            }
            default -> null;
        };
    }

    private LocalDate lerData(Cell cel) {
        if (cel == null || cel.getCellType() != CellType.NUMERIC || !DateUtil.isCellDateFormatted(cel)) {
            return null;
        }
        return cel.getLocalDateTimeCellValue().toLocalDate();
    }

    private boolean linhaVazia(Row linha, DataFormatter f) {
        for (Cell c : linha) {
            if (!f.formatCellValue(c).isBlank()) return false;
        }
        return true;
    }
}
```

### Por que ler célula com cuidado

| Armadilha | Detalhe |
|---|---|
| `getStringCellValue()` em célula numérica | Lança `IllegalStateException`. Verifique o `getCellType()` ou use o `DataFormatter` |
| `getNumericCellValue()` em célula de texto | Idem. O usuário pode digitar `"150"` como texto |
| **Data é número** | O Excel guarda data como `double`. Use `DateUtil.isCellDateFormatted(cel)` antes |
| **Fórmula** | `getCellType()` é `FORMULA`. O valor calculado está em `getCachedFormulaResultType()` e no valor em cache |
| **Célula nula** | `row.getCell(i)` devolve `null` para célula nunca criada. Sempre trate |
| **Linhas "fantasma"** | Linhas formatadas, porém vazias, aparecem na iteração. Ignore linhas sem conteúdo |
| **Separador decimal** | `1.234,50` (texto, formato brasileiro) não é o `1234.50` do Java. Converta |

### Importar com validação, não com confiança

- **Nunca confie** no que vem da planilha: valide tipo, faixa e tamanho de cada campo.
- Devolva **todos os erros por linha** (como no exemplo) em vez de parar no primeiro, para o usuário corrigir tudo de uma vez.
- Decida a política: **tudo ou nada** (uma transação, qualquer erro desfaz tudo) ou **parcial** (grava os válidos e relata os inválidos). Escolha conscientemente e documente.
- Para arquivos grandes, importe em **lotes** (por exemplo, `saveAll` de 500 em 500) e use `@Transactional` por lote.

### Arquivos enormes: leitura em streaming

O `WorkbookFactory.create(...)` carrega o arquivo todo, com a mesma pressão de memória do XSSF. Para dezenas de milhares de linhas ou mais, as opções são:

| Opção | Observação |
|---|---|
| API de eventos do POI (`XSSFReader` + `XSSFSheetXMLHandler`) | Nativa e eficiente, mas de **baixo nível** e verbosa |
| Bibliotecas de leitura em streaming de terceiros (por exemplo, *excel-streaming-reader*) | Oferecem uma API parecida com `Row`/`Cell`, escondendo o SAX |
| **Pedir CSV** para a carga em massa | Frequentemente a decisão mais sensata |

---

## Preenchendo um modelo pronto

Em muitas empresas o layout oficial vem de um `.xlsx` feito pelo time de negócio (logotipo, cores, cabeçalhos, fórmulas). Em vez de recriar tudo no código, **abra o modelo e preencha os dados**:

```java
public byte[] gerarDoModelo(List<Pedido> pedidos) {
    try (InputStream modelo = new ClassPathResource("templates/relatorio-pedidos.xlsx").getInputStream();
         Workbook wb = new XSSFWorkbook(modelo);
         ByteArrayOutputStream out = new ByteArrayOutputStream()) {

        Sheet aba = wb.getSheet("Pedidos");
        CellStyle estiloMoeda = aba.getRow(1).getCell(4).getCellStyle();     // reaproveita o estilo do modelo

        int linhaInicial = 1;                                                  // a linha 0 já tem o cabeçalho do modelo
        for (Pedido p : pedidos) {
            Row linha = aba.createRow(linhaInicial++);
            linha.createCell(0).setCellValue(p.id());
            linha.createCell(1).setCellValue(p.cliente());
            Cell total = linha.createCell(4);
            total.setCellValue(p.total().doubleValue());
            total.setCellStyle(estiloMoeda);
        }

        wb.getCreationHelper().createFormulaEvaluator().evaluateAll();       // recalcula as fórmulas do modelo
        wb.write(out);
        return out.toByteArray();

    } catch (IOException e) {
        throw new ExcelGenerationException("Falha ao preencher o modelo", e);
    }
}
```

| Vantagem | Cuidado |
|---|---|
| O time de negócio ajusta o layout **sem tocar no código** | Coloque o modelo no **classpath** (`src/main/resources/templates`) e versione junto |
| Logotipo, cores e gráficos já vêm prontos | Não renomeie abas/células sem avisar: o código depende delas |
| Fórmulas do modelo continuam funcionando | Use **nomes definidos** (*named ranges*) em vez de endereços fixos, que quebram quando o layout muda |

---

## Testando

Como o resultado é um arquivo, o teste **lê o que foi gerado** com o próprio POI:

```java
class PedidoExcelServiceTest {

    private final PedidoExcelService service = new PedidoExcelService();

    @Test
    void deveGerarPlanilhaComCabecalhoDadosETotal() throws IOException {
        Pedido pedido = new Pedido(1L, "Ana Souza", LocalDate.of(2026, 12, 9), "PAGO",
                List.of(new ItemPedido("Teclado", 2, new BigDecimal("150.00"))));

        byte[] arquivo = service.gerar(List.of(pedido));

        try (Workbook wb = WorkbookFactory.create(new ByteArrayInputStream(arquivo))) {
            Sheet aba = wb.getSheet("Pedidos");

            assertEquals("Cliente", aba.getRow(0).getCell(1).getStringCellValue());      // cabeçalho
            assertEquals("Ana Souza", aba.getRow(1).getCell(1).getStringCellValue());     // dado
            assertEquals(300.00, aba.getRow(1).getCell(4).getNumericCellValue(), 0.001);  // 2 x 150
            assertEquals("SUM(E2:E2)", aba.getRow(2).getCell(4).getCellFormula());        // fórmula do total
        }
    }

    @Test
    void deveGravarDataComoDataENaoComoTexto() throws IOException {
        Pedido pedido = new Pedido(1L, "Ana", LocalDate.of(2026, 12, 9), "PAGO",
                List.of(new ItemPedido("Item", 1, BigDecimal.TEN)));

        try (Workbook wb = WorkbookFactory.create(new ByteArrayInputStream(service.gerar(List.of(pedido))))) {
            Cell cel = wb.getSheet("Pedidos").getRow(1).getCell(2);

            assertTrue(DateUtil.isCellDateFormatted(cel));                                // é data de verdade
            assertEquals(LocalDate.of(2026, 12, 9), cel.getLocalDateTimeCellValue().toLocalDate());
        }
    }
}
```

Para testar o **Controller**, use `MockMvc` e confira o cabeçalho e o corpo:

```java
mockMvc.perform(get("/pedidos/exportar"))
        .andExpect(status().isOk())
        .andExpect(header().string("Content-Disposition", containsString(".xlsx")))
        .andExpect(content().contentType(
                "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"));
```

---

## Produção: segurança e desempenho

| Tema | Recomendação |
|---|---|
| **Upload malicioso (zip bomb)** | Um `.xlsx` é um ZIP. O POI já tem proteções (`ZipSecureFile`) contra arquivos que se expandem absurdamente. **Não as desligue** e mantenha o POI **atualizado** (as versões recentes corrigiram várias falhas de segurança) |
| **Validar o upload** | Limite o tamanho (`multipart.max-file-size`), confira a extensão **e** tente abrir com o POI: não confie só em `Content-Type`, que o cliente controla |
| **Injeção de fórmula** | Gravar texto com `setCellValue(String)` o guarda como **texto**, e o Excel não o executa. O risco clássico (`=`, `+`, `-`, `@` no início) é do **CSV**. Se você também exporta CSV de dados de usuários, escape esses prefixos |
| **Dados sensíveis** | Autorize **quem pode exportar o quê** (não só estar logado) e não registre o conteúdo em log |
| **Memória** | XSSF para pequeno/médio. Para exportação grande: SXSSF + paginação + `Slice` |
| **Exportação longa** | Faça assíncrona: job, armazenamento (disco ou S3), e um link para baixar quando ficar pronto |
| **Transações** | Não mantenha `@Transactional` aberta durante toda a montagem do arquivo. Leia os dados em páginas |
| **Concorrência** | `Workbook`, `Sheet`, `CellStyle` são **por exportação**. Nunca compartilhe entre requisições |
| **Temporários** | O SXSSF grava em disco temporário: monitore o espaço de `java.io.tmpdir` e garanta o `close()` |

---

## Boas práticas

- [x] Declarar como **interface** (`Workbook`, `Sheet`) e trocar a implementação conforme o volume
- [x] Usar **`try-with-resources`** e sempre fechar o `Workbook`
- [x] **Criar os estilos uma vez** e reutilizar. Nunca dentro do laço de linhas
- [x] Gravar **números como número** e **datas como data**, com formato de exibição na célula
- [x] Para volume grande, **SXSSF + paginação** (`Slice`) + larguras de coluna fixas
- [x] **Congelar o cabeçalho** e aplicar **filtro automático** em planilhas de dados
- [x] **Isolar** o POI em um serviço/exportador (o resto do sistema não conhece `Cell`)
- [x] Descrever as colunas de forma declarativa (`Coluna<T>`) em vez de repetir laços
- [x] **Validar** tudo o que vem de upload e devolver os **erros por linha**
- [x] Manter o POI **atualizado** e não desabilitar as proteções contra zip bomb
- [x] Devolver o `Content-Type` correto e o nome do arquivo com `ContentDisposition`
- [x] Testar lendo o arquivo gerado com o próprio POI
- [x] Para integração entre sistemas, **preferir CSV/JSON/API** em vez de planilha

---

## Erros comuns

| Erro | Causa provável | Como resolver |
|---|---|---|
| Data aparece como `46000` | Célula sem estilo de data | Aplicar `CellStyle` com `dd/mm/yyyy` |
| Cor de fundo não aparece | Faltou o padrão de preenchimento | `setFillPattern(FillPatternType.SOLID_FOREGROUND)` |
| `The maximum number of cell styles was exceeded` | `createCellStyle()` dentro do laço | Criar os estilos uma vez e reutilizar |
| `IllegalArgumentException: Invalid row number (1048576)` | Passou do limite do `.xlsx` | Dividir em várias abas/arquivos ou exportar CSV |
| `IllegalStateException: Cannot get a STRING value from a NUMERIC cell` | Leu a célula com o getter errado | Checar `getCellType()` ou usar `DataFormatter` |
| `NullPointerException` ao ler | `row.getCell(i)` devolve `null` em célula vazia | Tratar `null` |
| `OutOfMemoryError` ao exportar | `XSSFWorkbook` com muitas linhas | `SXSSFWorkbook` + paginação |
| `autoSizeColumn` lançando erro ou largura errada | Sem fontes no sistema (Docker enxuto) ou ambiente sem interface gráfica | Instalar `fontconfig` + fontes, usar `-Djava.awt.headless=true`, ou largura fixa |
| Excel diz "encontrou conteúdo ilegível" | Arquivo gravado depois de fechado, `Content-Type` errado, ou escrita parcial | Gravar uma única vez (`write`), com tipo `.xlsx` correto |
| Fórmula sem valor ao ler no Java | O POI não calcula ao gravar | `FormulaEvaluator.evaluate(...)` |
| Fórmula somando linhas erradas | Confusão entre índice zero-based e linha do Excel | Lembrar: índice `0` = linha 1 |
| `NoSuchMethodError` / conflito de `commons-*` | O BOM do Spring Boot forçou versão antiga | `mvn dependency:tree` e alinhar versões |
| `UnsupportedClassVersionError` | POI 6.x (Java 17) em runtime mais antigo | Subir o Java ou ficar no POI 5.5.x |
| Zip bomb detected / `Tried to allocate an array of length...` | Arquivo suspeito ou muito grande | Manter as proteções, limitar o upload; só ajustar limites (`ZipSecureFile`, `IOUtils`) com consciência |
| Arquivos temporários acumulando | `SXSSFWorkbook` não fechado | Sempre `close()` |

---

## Referências

- [Apache POI: página oficial e downloads](https://poi.apache.org/)
- [Apache POI: histórico de versões (changes)](https://poi.apache.org/changes.html)
- [Apache POI Spreadsheet: guia de uso (Quick Guide)](https://poi.apache.org/components/spreadsheet/quick-guide.html)
- [Apache POI: SXSSF (escrita em streaming)](https://poi.apache.org/components/spreadsheet/how-to.html#sxssf)
- [Apache POI: segurança no processamento de arquivos](https://poi.apache.org/security.html)
- [Spring Framework: `StreamingResponseBody`](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
