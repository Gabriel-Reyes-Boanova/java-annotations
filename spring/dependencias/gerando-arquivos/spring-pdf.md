# Gerando PDFs no Java e no Spring: OpenPDF, iText e JasperReports

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![OpenPDF](https://img.shields.io/badge/OpenPDF-3.0.x-blue)
![iText](https://img.shields.io/badge/iText%20Core-9.x-red)
![JasperReports](https://img.shields.io/badge/JasperReports-7.x-green)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Material de estudo e consulta. Os exemplos usam o mesmo domínio (um **Pedido** com itens) nas três bibliotecas, para você comparar o código lado a lado. Para gerar **planilhas**, veja o [.md de Excel com Apache POI](./spring-excell.md).

## Sumário

- [Três jeitos de gerar um PDF](#três-jeitos-de-gerar-um-pdf)
- [Licenças: leia antes de escolher](#licenças-leia-antes-de-escolher)
- [Dependências](#dependências)
- [Domínio usado nos exemplos](#domínio-usado-nos-exemplos)
- [OpenPDF](#openpdf)
- [iText Core 9](#itext-core-9)
- [JasperReports 7](#jasperreports-7)
- [Entregando o PDF no Spring (Controller)](#entregando-o-pdf-no-spring-controller)
- [Comparativo e como escolher](#comparativo-e-como-escolher)
- [Produção: desempenho, memória e segurança](#produção-desempenho-memória-e-segurança)
- [Testando a geração de PDF](#testando-a-geração-de-pdf)
- [Boas práticas](#boas-práticas)
- [Erros comuns](#erros-comuns)
- [Referências](#referências)

---

## Três jeitos de gerar um PDF

| Abordagem | Como funciona | Ferramentas | Quando faz sentido |
|---|---|---|---|
| **Programática** | Você **desenha** o documento em código: parágrafos, tabelas, imagens | **OpenPDF**, **iText** | Documentos de layout fixo e simples ou médio: comprovantes, contratos, etiquetas, faturas |
| **Template + dados** | Um **modelo visual** (`.jrxml`) é preenchido com dados | **JasperReports** | Relatórios com agrupamentos, subtotais, vários layouts, ou quando alguém não-dev edita o modelo |
| **HTML para PDF** | Você escreve HTML + CSS e o motor converte | `openpdf-html`, pdfHTML (iText), Chromium headless | Quando o time já domina HTML/CSS e usa Thymeleaf |

```mermaid
flowchart TD
    A[Preciso gerar um PDF] --> B{O layout muda com frequência<br/>ou é editado por não-devs?}
    B -->|Sim| C[JasperReports<br/>modelo .jrxml]
    B -->|Não| D{Precisa de PDF/A, PDF/UA<br/>ou assinatura certificada?}
    D -->|Sim, e há orçamento| E[iText com licença comercial]
    D -->|Não| F{Prefere montar com HTML e CSS?}
    F -->|Sim| G[openpdf-html + Thymeleaf]
    F -->|Não| H[OpenPDF<br/>desenho em código]
```

---

## Licenças: leia antes de escolher

Em PDF, **a licença pesa tanto quanto a API**. É o ponto que mais surpreende times depois que o sistema já está em produção.

| Biblioteca | Licença | O que isso significa na prática |
|---|---|---|
| **OpenPDF** | LGPL 2.1 **ou** MPL 2.0 (à sua escolha) | Pode usar em sistema fechado e comercial sem pagar. Alterações na **própria biblioteca** devem ser compartilhadas |
| **iText Core** | **AGPL v3** ou licença **comercial** | Com a AGPL, oferecer o sistema como serviço pela rede pode obrigar a **abrir o código-fonte de todo o sistema**. Para sistema fechado, é preciso a licença comercial (paga) |
| **JasperReports** | LGPL v3 | Livre para uso comercial, com as mesmas regras de LGPL |

> [!WARNING]
> Adicionar o `itext-core` "só para testar" e esquecer no projeto é um erro clássico. Se o sistema é proprietário, **confirme a licença antes**. Isto é uma orientação técnica geral, não aconselhamento jurídico: em caso de dúvida, consulte o jurídico da empresa.

O **OpenPDF** nasceu como fork do **iText 4** (último iText sob LGPL/MPL), criado justamente quando o iText mudou para AGPL. Por isso a API dele é parecida com a do iText antigo e **não é compatível** com a do iText 7, 8 e 9.

---

## Dependências

### OpenPDF

```xml
<properties>
    <openpdf.version>3.0.x</openpdf.version> <!-- use a versão estável mais recente da linha 3.0 -->
</properties>

<dependency>
    <groupId>com.github.librepdf</groupId>
    <artifactId>openpdf</artifactId>
    <version>${openpdf.version}</version>
</dependency>
```

| Linha | Java mínimo | Pacote para importar |
|---|---|---|
| 1.3.x | 8 | `com.lowagie.text...` |
| 1.4.x | 11 | `com.lowagie.text...` |
| 2.0.x | 17 | `com.lowagie.text...` |
| 2.4.x | 21 | migração para `org.openpdf` iniciada |
| **3.0.x** | 21 | **`org.openpdf.text...`** (o `com.lowagie` foi removido) |
| 4.0.x | 25 | `org.openpdf.text...` |

> [!IMPORTANT]
> Tutoriais antigos usam `com.lowagie.text.*`. A partir do **OpenPDF 3.0** o pacote é `org.openpdf.text.*`. Se o import `com.lowagie` não resolve, é por isso. A linha 3.0.x continua sendo mantida para quem está no Java 21, e a 4.0 exige Java 25.

Módulos opcionais do mesmo projeto:

| Artefato | Para que serve |
|---|---|
| `openpdf-fonts-extra` | Fontes UTF-8 embutidas (Liberation) para acentos e símbolos sem precisar de arquivo `.ttf` |
| `openpdf-html` | HTML + CSS para PDF (fork do Flying Saucer) |
| `openpdf-renderer` | Renderiza páginas de PDF como imagem (miniaturas, pré-visualização) |
| `org.bouncycastle:bcpkix-jdk18on` | Necessário para **assinatura digital** |

### iText Core 9

```xml
<dependency>
    <groupId>com.itextpdf</groupId>
    <artifactId>itext-core</artifactId>
    <version>9.x.x</version>      <!-- confira a versão estável mais recente -->
    <type>pom</type>              <!-- é um agregador: traz kernel, layout, forms, sign, svg... -->
</dependency>
```

> [!NOTE]
> O `itext-core` é um artefato do tipo `pom` que agrega vários módulos (`kernel`, `layout`, `forms`, `sign`, `barcodes`, `pdfua`...). Por isso o `<type>pom</type>`. Se quiser algo mais enxuto, dependa só de `kernel` e `layout`.

### JasperReports 7

O JasperReports 7 **dividiu o antigo JAR único em vários artefatos**. O PDF, por exemplo, deixou de vir no núcleo:

```xml
<properties>
    <jasper.version>7.x.x</jasper.version>
</properties>

<!-- Núcleo: compilação, preenchimento e modelo -->
<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports</artifactId>
    <version>${jasper.version}</version>
</dependency>

<!-- Exportação para PDF (sem ele: JRRuntimeException ao exportar) -->
<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-pdf</artifactId>
    <version>${jasper.version}</version>
</dependency>

<!-- Fontes (DejaVu) para acentuação consistente -->
<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-fonts</artifactId>
    <version>${jasper.version}</version>
</dependency>
```

> [!WARNING]
> **Migrando do 6.x para o 7.x?** O formato do `.jrxml` mudou (o parser passou a usar Jackson XML), os `.jrxml` do 6 **não abrem** no 7 e os `.jasper` compilados precisam ser recompilados. A conversão é feita pelo **Jaspersoft Studio 7**. Além disso, o 7 migrou para Jakarta.

> [!WARNING]
> **Conflito de versão do OpenPDF.** O `jasperreports-pdf` usa o OpenPDF por baixo, e ele é o **mesmo artefato** (`com.github.librepdf:openpdf`) que você declara para usar direto. O Maven escolhe **uma única versão** para o projeto inteiro. Se você usar OpenPDF 3.x e o JasperReports ao mesmo tempo, rode `mvn dependency:tree` e confirme qual versão foi resolvida e se o JasperReports a suporta. Em caso de conflito, separe a geração em módulos diferentes.

---

## Domínio usado nos exemplos

```java
public record ItemPedido(String produto, int quantidade, BigDecimal precoUnitario) {

    public BigDecimal subtotal() {
        return precoUnitario.multiply(BigDecimal.valueOf(quantidade));
    }
}

public record Pedido(Long id, String cliente, LocalDate data, List<ItemPedido> itens) {

    public BigDecimal total() {
        return itens.stream()
                .map(ItemPedido::subtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

> [!TIP]
> Alimente a geração de PDF com **DTOs/records já carregados**, e não com entidades JPA. Uma entidade com relacionamento *lazy* estoura `LazyInitializationException` no meio do desenho do PDF, longe de onde o problema nasceu.

Exceção própria para isolar a biblioteca do resto do sistema:

```java
public class PdfGenerationException extends RuntimeException {
    public PdfGenerationException(String mensagem, Throwable causa) {
        super(mensagem, causa);
    }
}
```

---

## OpenPDF

### Conceitos

Um PDF no OpenPDF é montado em camadas:

| Classe | Papel |
|---|---|
| `Document` | O documento em si: tamanho de página, margens, `open()`/`close()` |
| `PdfWriter` | Quem **escreve** os bytes no destino (arquivo, `OutputStream`). Liga o `Document` ao destino |
| `Paragraph` | Bloco de texto com quebra de linha antes e depois |
| `Phrase` | Trecho de texto em linha, usado dentro de células |
| `Chunk` | O menor pedaço de texto, com uma única fonte |
| `Font` / `FontFactory` | Fonte, tamanho, estilo e cor |
| `PdfPTable` / `PdfPCell` | Tabela e célula |
| `Image` | Imagem (PNG, JPEG...) |
| `PdfPageEventHelper` | Ganchos de ciclo de vida: cabeçalho, rodapé, marca d'água, numeração |

> [!NOTE]
> A unidade de medida do PDF é o **ponto** (1/72 de polegada). Uma página A4 tem aproximadamente 595 x 842 pontos.

### Primeiro exemplo: Hello World

```java
import org.openpdf.text.Document;
import org.openpdf.text.DocumentException;
import org.openpdf.text.PageSize;
import org.openpdf.text.Paragraph;
import org.openpdf.text.pdf.PdfWriter;

import java.io.FileOutputStream;
import java.io.IOException;

public class HelloPdf {

    public static void main(String[] args) throws IOException, DocumentException {
        Document document = new Document(PageSize.A4, 40, 40, 60, 60);  // esquerda, direita, topo, baixo

        try (FileOutputStream out = new FileOutputStream("hello.pdf")) {
            PdfWriter.getInstance(document, out);   // liga o documento ao destino
            document.open();                        // só depois do open() dá para adicionar conteúdo
            document.add(new Paragraph("Olá, PDF!"));
        } finally {
            if (document.isOpen()) {
                document.close();                   // fecha e grava o rodapé do arquivo
            }
        }
    }
}
```

A ordem importa: **criar o `Document` → `PdfWriter.getInstance` → `open()` → adicionar conteúdo → `close()`**. Adicionar conteúdo antes do `open()` lança exceção.

### Exemplo real: comprovante de pedido

```java
@Service
public class PedidoPdfService {

    private static final Color AZUL = new Color(0x1F, 0x3A, 0x5F);

    private static final Font TITULO   = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 18, AZUL);
    private static final Font NORMAL   = FontFactory.getFont(FontFactory.HELVETICA, 11);
    private static final Font CABECALHO = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 10, Color.WHITE);

    public byte[] gerar(Pedido pedido) {
        // NumberFormat NÃO é thread-safe: crie por chamada, nunca em campo estático
        NumberFormat moeda = NumberFormat.getCurrencyInstance(Locale.of("pt", "BR"));

        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document document = new Document(PageSize.A4, 40, 40, 60, 60);

        try {
            PdfWriter writer = PdfWriter.getInstance(document, out);
            writer.setPageEvent(new RodapeComPaginacao());     // um evento NOVO por documento
            document.open();

            // 1) Título e dados do pedido
            Paragraph titulo = new Paragraph("Pedido #" + pedido.id(), TITULO);
            titulo.setSpacingAfter(8);
            document.add(titulo);
            document.add(new Paragraph("Cliente: " + pedido.cliente(), NORMAL));
            document.add(new Paragraph("Data: " + pedido.data().format(
                    DateTimeFormatter.ofPattern("dd/MM/yyyy")), NORMAL));

            // 2) Tabela de itens
            PdfPTable tabela = new PdfPTable(new float[]{4, 1, 2, 2});   // larguras proporcionais
            tabela.setWidthPercentage(100);
            tabela.setSpacingBefore(16);
            tabela.setHeaderRows(1);                                      // repete o cabeçalho em cada página

            for (String coluna : List.of("Produto", "Qtd.", "Unitário", "Subtotal")) {
                PdfPCell cel = new PdfPCell(new Phrase(coluna, CABECALHO));
                cel.setBackgroundColor(AZUL);
                cel.setHorizontalAlignment(Element.ALIGN_CENTER);
                cel.setPadding(6);
                tabela.addCell(cel);
            }

            for (ItemPedido item : pedido.itens()) {
                tabela.addCell(celula(item.produto(), Element.ALIGN_LEFT));
                tabela.addCell(celula(String.valueOf(item.quantidade()), Element.ALIGN_RIGHT));
                tabela.addCell(celula(moeda.format(item.precoUnitario()), Element.ALIGN_RIGHT));
                tabela.addCell(celula(moeda.format(item.subtotal()), Element.ALIGN_RIGHT));
            }
            document.add(tabela);

            // 3) Total
            Paragraph total = new Paragraph("Total: " + moeda.format(pedido.total()),
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13));
            total.setAlignment(Element.ALIGN_RIGHT);
            total.setSpacingBefore(12);
            document.add(total);

        } catch (DocumentException e) {
            throw new PdfGenerationException("Falha ao gerar o PDF do pedido " + pedido.id(), e);
        } finally {
            if (document.isOpen()) {
                document.close();
            }
        }
        return out.toByteArray();
    }

    private PdfPCell celula(String texto, int alinhamento) {
        PdfPCell cel = new PdfPCell(new Phrase(texto, NORMAL));
        cel.setHorizontalAlignment(alinhamento);
        cel.setPadding(5);
        return cel;
    }
}
```

Imports usados (OpenPDF 3.x):

```java
import java.awt.Color;                       // o OpenPDF usa java.awt.Color
import org.openpdf.text.Document;
import org.openpdf.text.DocumentException;
import org.openpdf.text.Element;
import org.openpdf.text.Font;
import org.openpdf.text.FontFactory;
import org.openpdf.text.PageSize;
import org.openpdf.text.Paragraph;
import org.openpdf.text.Phrase;
import org.openpdf.text.pdf.PdfPCell;
import org.openpdf.text.pdf.PdfPTable;
import org.openpdf.text.pdf.PdfWriter;
```

**Pontos que merecem atenção:**

- `setHeaderRows(1)` repete o cabeçalho quando a tabela passa para a próxima página.
- As larguras `{4, 1, 2, 2}` são **proporções**, não pixels: a coluna do produto ocupa 4/9 da tabela.
- A tabela cresce sozinha e quebra de página sozinha. Você não calcula posição manualmente.

### Rodapé com "Página X de Y"

O total de páginas só é conhecido no **fim**. A técnica clássica é reservar um espaço (`PdfTemplate`) e preenchê-lo ao fechar o documento:

```java
public class RodapeComPaginacao extends PdfPageEventHelper {

    private static final Font FONTE = FontFactory.getFont(FontFactory.HELVETICA, 9, Color.GRAY);
    private PdfTemplate totalPaginas;

    @Override
    public void onOpenDocument(PdfWriter writer, Document document) {
        totalPaginas = writer.getDirectContent().createTemplate(30, 12);   // "buraco" a preencher depois
    }

    @Override
    public void onEndPage(PdfWriter writer, Document document) {           // roda ao terminar CADA página
        PdfContentByte cb = writer.getDirectContent();
        String texto = "Página " + writer.getPageNumber() + " de ";
        float largura = FONTE.getCalculatedBaseFont(false).getWidthPoint(texto, FONTE.getSize());
        float y = document.bottom() - 20;

        ColumnText.showTextAligned(cb, Element.ALIGN_LEFT, new Phrase(texto, FONTE), document.left(), y, 0);
        cb.addTemplate(totalPaginas, document.left() + largura, y);        // posiciona o "buraco"
    }

    @Override
    public void onCloseDocument(PdfWriter writer, Document document) {     // agora o total é conhecido
        ColumnText.showTextAligned(totalPaginas, Element.ALIGN_LEFT,
                new Phrase(String.valueOf(writer.getPageNumber() - 1), FONTE), 0, 0, 0);
    }
}
```

> [!IMPORTANT]
> Esse evento **guarda estado** (`totalPaginas`). Crie uma instância nova por documento (`new RodapeComPaginacao()`) e nunca a registre como *bean singleton*, senão duas requisições simultâneas misturam o total de páginas.

Imports adicionais: `org.openpdf.text.pdf.ColumnText`, `PdfContentByte`, `PdfPageEventHelper`, `PdfTemplate`.

### Acentos e fontes

As fontes padrão (Helvetica, Times, Courier) cobrem o português do Brasil (Latin-1), então acentos funcionam. Para **símbolos fora do Latin-1** (emoji, outros alfabetos) ou para um **visual de marca**, embuta uma fonte TrueType:

```java
byte[] bytes = new ClassPathResource("fonts/Roboto-Regular.ttf").getContentAsByteArray();

BaseFont base = BaseFont.createFont(
        "Roboto-Regular.ttf",        // o nome só identifica; os bytes vêm abaixo
        BaseFont.IDENTITY_H,         // encoding Unicode
        BaseFont.EMBEDDED,           // embute a fonte no PDF (obrigatório para PDF/A)
        true, bytes, null);

Font roboto = new Font(base, 11);
```

Cacheie o `BaseFont` (é caro de criar e é seguro para reutilizar). Sem a fonte embutida, o PDF depende da fonte existir no computador de quem abre.

### Imagens (logotipo)

```java
Image logo = Image.getInstance(new ClassPathResource("img/logo.png").getContentAsByteArray());
logo.scaleToFit(120, 60);                 // cabe em 120x60 mantendo a proporção
logo.setAlignment(Element.ALIGN_RIGHT);
document.add(logo);
```

### Manipulando PDFs existentes

| Tarefa | Classes |
|---|---|
| Juntar PDFs | `PdfCopy` + `PdfReader` |
| Dividir | `PdfCopy`/`PdfSmartCopy` página a página |
| Marca d'água ou carimbo | `PdfStamper` (`getOverContent`/`getUnderContent`) |
| Proteger com senha | `PdfWriter.setEncryption(...)` |
| Extrair texto | `PdfTextExtractor` |

> [!NOTE]
> O OpenPDF 3.x trouxe utilitários de **processamento em lote com virtual threads** (`PdfBatchUtils`, `HtmlToPdfBatchUtils`) para merge, split, marca d'água e criptografia em volume. Vale conferir no Javadoc se você faz esse tipo de tarefa.

### HTML para PDF com `openpdf-html`

Para quem prefere montar o layout em **HTML + CSS** (por exemplo, com Thymeleaf renderizando uma fatura), o módulo `openpdf-html` converte o HTML em PDF sem navegador:

```
Pedido (dados) → Thymeleaf (template .html) → String HTML → openpdf-html → byte[] PDF
```

Ele cobre bem CSS 2.1 (tabelas, bordas, `@page`, quebras de página), mas **não é um navegador**: Flexbox e Grid não funcionam. Para HTML moderno com fidelidade total, o caminho é um Chromium headless (Playwright). A API do módulo mudou entre as versões 3.0.x, então confira o exemplo atual no repositório do projeto.

---

## iText Core 9

> [!WARNING]
> Relembrando: **AGPL ou licença comercial**. Os exemplos abaixo são para você conhecer a API, e para uso real em sistema fechado é preciso licenciar.

### O que muda em relação ao OpenPDF

O iText 7+ foi reescrito do zero. Separa o **PDF de baixo nível** (`kernel`) do **layout de alto nível** (`layout`).

| Conceito | OpenPDF | iText Core 9 |
|---|---|---|
| Pacote | `org.openpdf.text...` | `com.itextpdf.kernel...` e `com.itextpdf.layout...` |
| Documento | `Document` + `PdfWriter.getInstance(...)` | `PdfWriter` + `PdfDocument` + `Document` (3 objetos) |
| Texto | `Paragraph`, `Phrase`, `Chunk` | `Paragraph`, `Text` |
| Tabela | `PdfPTable`, `PdfPCell` | `Table`, `Cell` |
| Cor | `java.awt.Color` | `ColorConstants`, `DeviceRgb` |
| Larguras | `float[]` de proporções | `UnitValue.createPercentArray(float[])` |
| Cabeçalho/rodapé | `PdfPageEventHelper` | Event handlers (`PdfDocumentEvent.END_PAGE`) |
| Estilo | Objeto `Font` por texto | Métodos encadeados: `.setBold().setFontSize(12)` |

### Exemplo: o mesmo comprovante

```java
@Service
public class PedidoItextService {

    private static final DeviceRgb AZUL = new DeviceRgb(0x1F, 0x3A, 0x5F);

    public byte[] gerar(Pedido pedido) {
        NumberFormat moeda = NumberFormat.getCurrencyInstance(Locale.of("pt", "BR"));
        ByteArrayOutputStream out = new ByteArrayOutputStream();

        try (PdfWriter writer = new PdfWriter(out);                     // escreve os bytes
             PdfDocument pdf = new PdfDocument(writer);                 // estrutura interna do PDF
             Document doc = new Document(pdf, PageSize.A4)) {           // API de layout

            doc.setMargins(60, 40, 60, 40);                             // topo, direita, baixo, esquerda

            doc.add(new Paragraph("Pedido #" + pedido.id())
                    .setFontSize(18).setBold().setFontColor(AZUL));
            doc.add(new Paragraph("Cliente: " + pedido.cliente()));

            Table tabela = new Table(UnitValue.createPercentArray(new float[]{4, 1, 2, 2}))
                    .useAllAvailableWidth()
                    .setMarginTop(16);

            for (String titulo : List.of("Produto", "Qtd.", "Unitário", "Subtotal")) {
                tabela.addHeaderCell(new Cell()                          // cabeçalho se repete nas páginas
                        .add(new Paragraph(titulo).setBold().setFontColor(ColorConstants.WHITE))
                        .setBackgroundColor(AZUL)
                        .setTextAlignment(TextAlignment.CENTER));
            }

            for (ItemPedido item : pedido.itens()) {
                tabela.addCell(new Cell().add(new Paragraph(item.produto())));
                tabela.addCell(new Cell().add(new Paragraph(String.valueOf(item.quantidade())))
                        .setTextAlignment(TextAlignment.RIGHT));
                tabela.addCell(new Cell().add(new Paragraph(moeda.format(item.precoUnitario())))
                        .setTextAlignment(TextAlignment.RIGHT));
                tabela.addCell(new Cell().add(new Paragraph(moeda.format(item.subtotal())))
                        .setTextAlignment(TextAlignment.RIGHT));
            }
            doc.add(tabela);

            doc.add(new Paragraph("Total: " + moeda.format(pedido.total()))
                    .setBold().setFontSize(13).setTextAlignment(TextAlignment.RIGHT));

        } catch (IOException e) {
            throw new PdfGenerationException("Falha ao gerar o PDF do pedido " + pedido.id(), e);
        }
        return out.toByteArray();
    }
}
```

Imports principais:

```java
import com.itextpdf.kernel.colors.ColorConstants;
import com.itextpdf.kernel.colors.DeviceRgb;
import com.itextpdf.kernel.geom.PageSize;
import com.itextpdf.kernel.pdf.PdfDocument;
import com.itextpdf.kernel.pdf.PdfWriter;
import com.itextpdf.layout.Document;
import com.itextpdf.layout.element.Cell;
import com.itextpdf.layout.element.Paragraph;
import com.itextpdf.layout.element.Table;
import com.itextpdf.layout.properties.TextAlignment;
import com.itextpdf.layout.properties.UnitValue;
```

### Onde o iText se destaca

| Recurso | Observação |
|---|---|
| **PDF/A** (1 a 4) | Arquivamento de longo prazo, exigido em muitos processos legais |
| **PDF/UA** (1 e 2) | Acessibilidade (leitores de tela) |
| **Assinatura digital** (PAdES) | Assinatura certificada, com carimbo de tempo e validação |
| **Formulários** (AcroForm) | Preencher, extrair e achatar (*flatten*) campos |
| **SVG e códigos de barras** | Módulos `svg` e `barcodes` |
| **Add-ons comerciais** | `pdfHTML`, `pdfSweep` (redação), `pdfOCR`... |

Se você precisa de **PDF/A ou assinatura com validade jurídica** e tem orçamento, o iText é a referência. Se não precisa, o OpenPDF resolve a maioria dos casos sem custo de licença.

---

## JasperReports 7

### Como funciona

O JasperReports separa **o desenho** (modelo) **dos dados**. Quem desenha o relatório pode nem ser programador.

```mermaid
flowchart LR
    A[Modelo .jrxml<br/>desenhado no Jaspersoft Studio] -->|JasperCompileManager| B[JasperReport<br/>.jasper compilado]
    C[Parâmetros<br/>Map] --> D
    E[Dados<br/>JRDataSource ou Connection] --> D
    B --> D[JasperFillManager<br/>preenche]
    D --> F[JasperPrint<br/>relatório já paginado]
    F --> G[Exportador<br/>PDF, XLSX, HTML, CSV...]
```

| Etapa | Classe | Observação |
|---|---|---|
| 1. Compilar | `JasperCompileManager` | `.jrxml` → `JasperReport`. **Operação cara**: faça uma vez e reutilize |
| 2. Preencher | `JasperFillManager` | Junta modelo + parâmetros + dados e devolve um `JasperPrint` |
| 3. Exportar | `JRPdfExporter` e outros | O mesmo `JasperPrint` vira PDF, XLSX, HTML, CSV... |

O modelo é dividido em **bandas** (*bands*) que se repetem conforme o conteúdo:

| Banda | Quando aparece |
|---|---|
| `title` | Uma vez, no início |
| `pageHeader` / `pageFooter` | Em toda página |
| `columnHeader` | Cabeçalho das colunas, repete a cada página |
| `detail` | **Uma vez por registro** (as linhas da tabela) |
| `summary` | Uma vez, no fim (totais) |
| `group header/footer` | A cada mudança de grupo (subtotais por cliente, por exemplo) |

### Modelo `src/main/resources/reports/pedido.jrxml`

```xml
<jasperReport name="pedido" language="java"
              pageWidth="595" pageHeight="842" columnWidth="515"
              leftMargin="40" rightMargin="40" topMargin="40" bottomMargin="40">

  <!-- Parâmetros: valores que o Java passa para o relatório (cabeçalho, totais) -->
  <parameter name="NUMERO"  class="java.lang.Long"/>
  <parameter name="CLIENTE" class="java.lang.String"/>
  <parameter name="TOTAL"   class="java.math.BigDecimal"/>

  <!-- Fields: colunas de CADA registro enviado como dados -->
  <field name="produto"       class="java.lang.String"/>
  <field name="quantidade"    class="java.lang.Integer"/>
  <field name="precoUnitario" class="java.math.BigDecimal"/>
  <field name="subtotal"      class="java.math.BigDecimal"/>

  <title height="60">
    <element kind="textField" x="0" y="0" width="515" height="30" fontSize="18.0" bold="true">
      <expression><![CDATA["Pedido #" + $P{NUMERO}]]></expression>
    </element>
    <element kind="textField" x="0" y="35" width="515" height="20" fontSize="12.0">
      <expression><![CDATA["Cliente: " + $P{CLIENTE}]]></expression>
    </element>
  </title>

  <columnHeader height="24">
    <element kind="staticText" x="0"   y="0" width="255" height="24" bold="true" hTextAlign="Center">
      <text><![CDATA[Produto]]></text>
    </element>
    <element kind="staticText" x="255" y="0" width="70"  height="24" bold="true" hTextAlign="Center">
      <text><![CDATA[Qtd.]]></text>
    </element>
    <element kind="staticText" x="325" y="0" width="95"  height="24" bold="true" hTextAlign="Center">
      <text><![CDATA[Unitário]]></text>
    </element>
    <element kind="staticText" x="420" y="0" width="95"  height="24" bold="true" hTextAlign="Center">
      <text><![CDATA[Subtotal]]></text>
    </element>
  </columnHeader>

  <!-- detail: esta banda é repetida uma vez para cada item -->
  <detail>
    <band height="22">
      <element kind="textField" x="0" y="0" width="255" height="20">
        <expression><![CDATA[$F{produto}]]></expression>
      </element>
      <element kind="textField" x="255" y="0" width="70" height="20" hTextAlign="Right">
        <expression><![CDATA[$F{quantidade}]]></expression>
      </element>
      <element kind="textField" x="325" y="0" width="95" height="20" hTextAlign="Right" pattern="¤ #,##0.00">
        <expression><![CDATA[$F{precoUnitario}]]></expression>
      </element>
      <element kind="textField" x="420" y="0" width="95" height="20" hTextAlign="Right" pattern="¤ #,##0.00">
        <expression><![CDATA[$F{subtotal}]]></expression>
      </element>
    </band>
  </detail>

  <summary height="40">
    <element kind="textField" x="320" y="10" width="195" height="24" fontSize="13.0" bold="true"
             hTextAlign="Right" pattern="¤ #,##0.00">
      <expression><![CDATA[$P{TOTAL}]]></expression>
    </element>
  </summary>

  <pageFooter height="25">
    <element kind="textField" x="0" y="5" width="515" height="15" fontSize="9.0" hTextAlign="Center">
      <expression><![CDATA["Página " + $V{PAGE_NUMBER}]]></expression>
    </element>
  </pageFooter>
</jasperReport>
```

> [!NOTE]
> Esta é a sintaxe do **formato 7** (`<element kind="...">`), diferente do 6 (`<textField><reportElement/>`). Na prática, ninguém escreve `.jrxml` à mão: o fluxo normal é desenhar no **Jaspersoft Studio** (gratuito) e salvar o arquivo. Use este modelo só para entender a estrutura, e se algum atributo não for aceito na sua versão, gere o seu a partir do Studio.

Pontos para entender o modelo:

- `$P{NOME}` lê um **parâmetro**, `$F{nome}` lê um **campo** do registro atual e `$V{PAGE_NUMBER}` lê uma **variável** interna.
- `¤ #,##0.00` é o padrão de moeda. O símbolo (`R$`) vem do **locale** do relatório, que você define pelo Java (veja abaixo).
- Os nomes dos *fields* (`produto`, `quantidade`...) precisam bater com as **chaves** dos dados que o Java envia.

### Serviço Spring

```java
@Service
public class PedidoJasperService {

    private final JasperReport relatorio;       // compilado UMA vez, reutilizado em todas as chamadas

    public PedidoJasperService() {
        try (InputStream modelo = new ClassPathResource("reports/pedido.jrxml").getInputStream()) {
            this.relatorio = JasperCompileManager.compileReport(modelo);
        } catch (IOException | JRException e) {
            throw new IllegalStateException("Não foi possível compilar o relatório pedido.jrxml", e);
        }
    }

    public byte[] gerar(Pedido pedido) {
        // Parâmetros: cabeçalho e total
        Map<String, Object> parametros = new HashMap<>();
        parametros.put("NUMERO", pedido.id());
        parametros.put("CLIENTE", pedido.cliente());
        parametros.put("TOTAL", pedido.total());
        parametros.put(JRParameter.REPORT_LOCALE, Locale.of("pt", "BR"));    // define R$ e vírgula decimal

        // Dados: uma Map por linha. As chaves são os nomes dos <field> do modelo
        List<Map<String, ?>> linhas = pedido.itens().stream()
                .<Map<String, ?>>map(i -> Map.of(
                        "produto", i.produto(),
                        "quantidade", i.quantidade(),
                        "precoUnitario", i.precoUnitario(),
                        "subtotal", i.subtotal()))
                .toList();

        try {
            JasperPrint impressao = JasperFillManager.fillReport(
                    relatorio, parametros, new JRMapCollectionDataSource(linhas));

            ByteArrayOutputStream out = new ByteArrayOutputStream();
            JRPdfExporter exportador = new JRPdfExporter();
            exportador.setExporterInput(new SimpleExporterInput(impressao));
            exportador.setExporterOutput(new SimpleOutputStreamExporterOutput(out));
            exportador.exportReport();
            return out.toByteArray();

        } catch (JRException e) {
            throw new PdfGenerationException("Falha ao gerar o relatório do pedido " + pedido.id(), e);
        }
    }
}
```

Imports principais: `net.sf.jasperreports.engine.*` (`JasperReport`, `JasperPrint`, `JasperCompileManager`, `JasperFillManager`, `JRParameter`, `JRException`), `net.sf.jasperreports.engine.data.JRMapCollectionDataSource`, `net.sf.jasperreports.pdf.JRPdfExporter` (note o pacote `pdf`, vindo do artefato `jasperreports-pdf`) e `net.sf.jasperreports.export.SimpleExporterInput` / `SimpleOutputStreamExporterOutput`.

> [!TIP]
> **Por que `Map` e não o `record` direto?** O `JRBeanCollectionDataSource` lê os dados por *getters* (`getProduto()`), e *records* expõem `produto()`. Use `JRMapCollectionDataSource` (como acima) ou uma classe com getters. Confira também se a sua versão já suporta *records* no `JRBeanCollectionDataSource`.

### Fontes de dados

| Fonte | Classe | Uso |
|---|---|---|
| Lista de objetos | `JRBeanCollectionDataSource` | Dados já em memória (classes com getters) |
| Lista de mapas | `JRMapCollectionDataSource` | Dados já em memória, sem criar classe |
| SQL direto | `Connection` (+ `<query>` no modelo) | Relatório que consulta o banco sozinho |
| CSV, JSON, XML | `JRCsvDataSource`, `JsonDataSource`... | Dados de arquivos |
| Vazio | `JREmptyDataSource` | Relatório só com parâmetros |

> [!WARNING]
> Relatório com **SQL dentro do modelo** costuma virar problema: lógica de negócio escondida em XML, difícil de testar e de versionar. Em sistemas Spring, a abordagem mais sustentável é o **Java buscar e montar os dados** (com *repository* e DTO) e o modelo cuidar **só da apresentação**.

### Compilar uma vez, não a cada requisição

`compileReport` é lento (ele traduz as expressões do relatório em código Java e compila). Opções, da melhor para a pior:

1. **Compilar na inicialização** e guardar o `JasperReport` em campo, como no exemplo acima.
2. **Compilar no build** e carregar o `.jasper` pronto (mais rápido na partida).
3. Compilar a cada chamada. **Nunca faça isso em produção.**

O `JasperReport` compilado é seguro para uso por várias threads, então um único objeto atende todas as requisições.

> [!NOTE]
> Em tempo de execução o JasperReports precisa de um **compilador Java** para as expressões. Se você roda em uma imagem Docker só com JRE e vê erro de compilação do relatório, ou use um JDK, ou verifique a necessidade da extensão do compilador JDT (artefato `jasperreports-jdt`) na sua versão, ou compile no build.

### Fontes e Docker

Relatórios geram texto medindo fontes com o AWT. Em imagens Docker enxutas sem fontes instaladas aparecem erros como `Font ... is not available` ou textos cortados:

```dockerfile
# Exemplo (Debian/Ubuntu): instala o suporte a fontes
RUN apt-get update && apt-get install -y fontconfig fonts-dejavu-core && rm -rf /var/lib/apt/lists/*
```

```
# Em servidor, sem interface gráfica:
-Djava.awt.headless=true
```

O artefato `jasperreports-fonts` embute fontes (DejaVu) para o PDF independentemente do sistema operacional.

### Um modelo, vários formatos

O `JasperPrint` é neutro. Trocar o exportador troca o formato, sem refazer o relatório:

| Formato | Exportador |
|---|---|
| PDF | `JRPdfExporter` (artefato `jasperreports-pdf`) |
| HTML | `HtmlExporter` |
| CSV | `JRCsvExporter` |
| XLSX | exportador de Excel (extensão separada no 7.x, baseada no Apache POI) |

---

## Entregando o PDF no Spring (Controller)

```java
@RestController
@RequestMapping("/pedidos")
public class PedidoPdfController {

    private final PedidoService pedidoService;
    private final PedidoPdfService pdfService;

    public PedidoPdfController(PedidoService pedidoService, PedidoPdfService pdfService) {
        this.pedidoService = pedidoService;
        this.pdfService = pdfService;
    }

    @GetMapping(value = "/{id}/pdf", produces = MediaType.APPLICATION_PDF_VALUE)
    public ResponseEntity<byte[]> baixar(@PathVariable Long id) {
        Pedido pedido = pedidoService.buscar(id);           // carrega ANTES, fora da geração
        byte[] pdf = pdfService.gerar(pedido);

        ContentDisposition disposicao = ContentDisposition
                .attachment()                                // .inline() abre no navegador em vez de baixar
                .filename("pedido-" + id + ".pdf", StandardCharsets.UTF_8)
                .build();

        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, disposicao.toString())
                .header(HttpHeaders.CACHE_CONTROL, "no-store")   // documento pode ter dado sensível
                .contentType(MediaType.APPLICATION_PDF)
                .contentLength(pdf.length)
                .body(pdf);
    }
}
```

| Detalhe | Por quê |
|---|---|
| `produces = APPLICATION_PDF_VALUE` | Declara o tipo na rota e rejeita `Accept` incompatível |
| `ContentDisposition.attachment()` | Força o download. `inline()` abre na aba do navegador |
| `.filename(..., UTF_8)` | Codifica nomes com acento corretamente (RFC 6266) |
| `Cache-Control: no-store` | Evita que proxies e navegadores guardem um documento sensível |
| `contentLength` | Permite barra de progresso no download |

### PDFs grandes: não monte tudo em memória

Para documentos grandes, escreva direto na resposta com `StreamingResponseBody`:

```java
@GetMapping("/relatorio.pdf")
public ResponseEntity<StreamingResponseBody> relatorio() {
    StreamingResponseBody corpo = saida -> relatorioService.gerarEm(saida);   // escreve direto no OutputStream

    return ResponseEntity.ok()
            .contentType(MediaType.APPLICATION_PDF)
            .header(HttpHeaders.CONTENT_DISPOSITION,
                    ContentDisposition.attachment().filename("relatorio.pdf").build().toString())
            .body(corpo);
}
```

> [!WARNING]
> Quando a resposta já começou a ser enviada, **não dá mais para trocar o status HTTP**. Se a geração falhar no meio, o usuário recebe um arquivo corrompido. Valide tudo o que for possível **antes** de começar a escrever.

---

## Comparativo e como escolher

| Critério | OpenPDF | iText Core 9 | JasperReports 7 |
|---|---|---|---|
| Licença | LGPL/MPL (livre) | AGPL ou comercial | LGPL (livre) |
| Estilo | Código | Código | Modelo visual + código |
| Curva de aprendizado | Baixa | Média | Média (ferramenta + conceitos) |
| Quem altera o layout | Dev | Dev | Dev **ou** analista (Studio) |
| Relatório com grupos e subtotais | Manual | Manual | **Nativo** |
| PDF/A, PDF/UA | Limitado | **Referência** | Via configuração |
| Assinatura digital | Básica | **Completa** (PAdES) | Via exportador |
| Múltiplos formatos (XLSX, HTML...) | Não | Não | **Sim** |
| Desempenho em volume | Bom | Muito bom | Bom (com *virtualizer*) |
| Ideal para | Comprovantes, contratos, faturas | Compliance e assinatura | Relatórios gerenciais |

**Outras opções que vale conhecer:**

| Opção | Quando considerar |
|---|---|
| **Apache PDFBox** (Apache 2.0) | Ler, extrair texto, mesclar, dividir e preencher formulários. A criação é de nível mais baixo |
| **Chromium headless** (Playwright) | HTML/CSS moderno (Flexbox, Grid, fontes web) com fidelidade de navegador. Mais pesado de operar |
| **Serviço externo de PDF** | Quando a geração é complexa e você prefere isolá-la em outro serviço |

### Regra prática

1. **Comprovante, contrato, etiqueta, carta**: OpenPDF.
2. **Relatório gerencial com tabelas agrupadas, totais por grupo e manutenção por analistas**: JasperReports.
3. **PDF/A ou assinatura com validade jurídica** e orçamento: iText comercial.
4. **Layout já pronto em HTML/CSS**: `openpdf-html` ou Chromium headless.

---

## Produção: desempenho, memória e segurança

| Tema | Recomendação |
|---|---|
| **Memória** | `ByteArrayOutputStream` guarda o PDF inteiro na memória. Para arquivos grandes use streaming ou grave em armazenamento (disco, S3) e devolva um link |
| **Geração demorada** | Se levar segundos, não segure a requisição: crie um **job assíncrono** (`@Async`, fila), gere, armazene e avise o usuário |
| **Concorrência** | Os objetos de documento (`Document`, `PdfWriter`, `JasperPrint`) são **por requisição**. Só `JasperReport` compilado e `BaseFont` podem ser compartilhados |
| **Transações** | Não gere PDF dentro de `@Transactional`: você segura uma conexão do banco enquanto o CPU trabalha |
| **Virtual threads** | Ajudam quando a geração faz I/O (buscar imagens, gravar em storage). A parte de CPU continua limitada pelos núcleos |
| **Relatórios enormes** (Jasper) | Use `JRFileVirtualizer`, que paginam em disco e evitam `OutOfMemoryError` |
| **Dados sensíveis** | Não logue o conteúdo do PDF. Use `Cache-Control: no-store` e valide **quem pode baixar** cada documento (autorização por pedido, não só login) |
| **Entrada do usuário** | Texto vindo do usuário vai direto para o PDF. Em HTML→PDF, **escape** o conteúdo para não injetar marcação |
| **Armazenamento** | Se o documento tem valor legal, grave **o PDF gerado**, e não só os dados, para sempre reproduzir exatamente o que foi emitido |

---

## Testando a geração de PDF

Um PDF é binário, mas dá para testar o **texto** dele:

```java
class PedidoPdfServiceTest {

    private final PedidoPdfService service = new PedidoPdfService();

    @Test
    void deveGerarPdfComDadosDoPedido() throws IOException {
        Pedido pedido = new Pedido(10L, "Ana Souza", LocalDate.of(2026, 12, 9),
                List.of(new ItemPedido("Teclado", 2, new BigDecimal("150.00"))));

        byte[] pdf = service.gerar(pedido);

        assertTrue(new String(pdf, 0, 5, StandardCharsets.US_ASCII).startsWith("%PDF-"));  // assinatura do formato

        PdfReader leitor = new PdfReader(pdf);
        String texto = new PdfTextExtractor(leitor).getTextFromPage(1);
        leitor.close();

        assertTrue(texto.contains("Pedido #10"));
        assertTrue(texto.contains("Ana Souza"));
        assertTrue(texto.contains("Teclado"));
    }
}
```

`PdfReader` e `PdfTextExtractor` vêm de `org.openpdf.text.pdf` e `org.openpdf.text.pdf.parser`. Esse teste vale para qualquer das três bibliotecas, porque o resultado é um PDF.

Para testar **aparência** (layout quebrado, sobreposição), converta a página em imagem (`openpdf-renderer` ou PDFBox) e compare com uma imagem de referência, ou apenas inspecione manualmente em mudanças de layout.

---

## Boas práticas

- [x] **Checar a licença** antes de adicionar a dependência (principalmente o iText)
- [x] Usar **DTOs/records carregados** na geração, nunca entidades JPA *lazy*
- [x] **Isolar** a biblioteca atrás de um serviço (`PedidoPdfService`) para poder trocá-la
- [x] Criar objetos com estado (`Document`, `PdfWriter`, eventos de página) **por requisição**
- [x] **Compilar o modelo do Jasper uma vez** e reutilizar o `JasperReport`
- [x] **Embutir fontes** quando o PDF sai do sistema (e é obrigatório em PDF/A)
- [x] Instanciar `NumberFormat` e `SimpleDateFormat` **por chamada** (não são thread-safe) ou usar `DateTimeFormatter`
- [x] Devolver `Content-Disposition` com nome de arquivo codificado em UTF-8
- [x] Usar `Cache-Control: no-store` em documentos sensíveis
- [x] **Autorizar** o acesso a cada documento, e não só autenticar o usuário
- [x] Não gerar PDF pesado dentro de transação nem na thread da requisição, quando demorar
- [x] Cobrir a geração com **testes** que leem o texto do PDF
- [x] Em Docker, **instalar fontes** e usar `-Djava.awt.headless=true`

---

## Erros comuns

| Erro | Causa provável | Como resolver |
|---|---|---|
| `package com.lowagie.text does not exist` | OpenPDF 3.x usa `org.openpdf.text` | Trocar os imports |
| `The document is not open` | Adicionou conteúdo antes de `document.open()` | Respeitar a ordem: `getInstance` → `open` → `add` → `close` |
| PDF vazio ou corrompido | Esqueceu de chamar `close()`, ou leu `out.toByteArray()` antes de fechar | Fechar o documento (`finally`) **antes** de ler os bytes |
| Acentos viram `?` ou quadrados | Fonte sem o glifo | Embutir fonte TrueType com `IDENTITY_H` |
| `Page X de Y` errado ou misturado entre usuários | Evento de página compartilhado entre requisições | Nova instância por documento |
| `JRRuntimeException` citando `jasperreports-pdf` | Dependência de PDF ausente no JasperReports 7 | Adicionar `jasperreports-pdf` |
| `.jrxml` do 6.x não abre no 7.x | Formato do modelo mudou | Converter com o Jaspersoft Studio 7 |
| Relatório lento a cada requisição | Compilando o `.jrxml` toda vez | Compilar na inicialização |
| `Font ... is not available` / texto cortado no Docker | Imagem sem fontes | Instalar `fontconfig` e fontes, usar `jasperreports-fonts` |
| `NoSuchMethodError` em classe do OpenPDF dentro do Jasper | Duas versões do OpenPDF no classpath | `mvn dependency:tree` e alinhar a versão |
| `LazyInitializationException` ao gerar | Entidade JPA com relacionamento *lazy* | Converter para DTO antes |
| `OutOfMemoryError` em relatório grande | Relatório inteiro em memória | *Virtualizer* (Jasper), streaming e geração assíncrona |
| Download abre como texto no navegador | `Content-Type` incorreto | `MediaType.APPLICATION_PDF` |

---

## Referências

- [OpenPDF no GitHub (README, wiki e changelogs)](https://github.com/LibrePDF/OpenPDF)
- [OpenPDF: notas de versão 3.0.0 (mudança de pacote para org.openpdf)](https://github.com/LibrePDF/OpenPDF/releases/tag/3.0.0)
- [iText Core: documentação e licenciamento](https://itextpdf.com/products/itext-core)
- [JasperReports Library no GitHub](https://github.com/Jaspersoft/jasperreports)
- [Jaspersoft Studio (designer de relatórios)](https://community.jaspersoft.com/)
- [Apache PDFBox](https://pdfbox.apache.org/)
- [Spring Framework: `StreamingResponseBody` e respostas assíncronas](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
