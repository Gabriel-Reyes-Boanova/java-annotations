<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=MapStruct%20no%20Spring%20Boot%3A%20mapeando%20entidade%20e%20DTO&fontColor=ffffff&fontSize=34" />

#  MapStruct no Spring Boot: mapeando entidade e DTO

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![MapStruct](https://img.shields.io/badge/MapStruct-1.6.3-red)

Guia prático sobre **MapStruct**: como ele gera o código que converte entidades em DTOs e vice-versa. É a continuação do [guia de DTO](dto.md).

##  Sumário

- [O que é MapStruct?](#o-que-é-mapstruct)
- [O caminho da geração](#o-caminho-da-geração)
- [Passo a passo](#passo-a-passo)
- [Recursos do @Mapping](#recursos-do-mapping)
- [Objetos aninhados e listas](#objetos-aninhados-e-listas)
- [Atualização: PUT e PATCH](#atualização-put-e-patch)
- [Testando o mapper](#testando-o-mapper)
- [Erros comuns](#erros-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)
- [Por dentro do código gerado](#por-dentro-do-código-gerado)
- [Convertendo enums](#convertendo-enums)
- [Várias origens](#várias-origens)

## O que é MapStruct?

É um **processador de anotações**: você declara uma interface, e ele escreve a implementação **em tempo de compilação**.

| | Manual | MapStruct | ModelMapper |
|---|---|---|---|
| **Quem escreve** | Você | O compilador | Reflexão em execução |
| **Erro aparece** | Na compilação | Na compilação | Ao rodar |
| **Código repetitivo** | Muito | Pouco | Pouco |

> [!NOTE]
> Mapear não é automatizar um processo da aplicação: é **gerar código de conversão**. Por isso fica junto dos DTOs.

## O caminho da geração

```mermaid
flowchart LR
    I[Interface @Mapper] --> P[mapstruct-processor<br/>na compilação]
    P --> C[EmployeeMapperImpl]
    C --> S[Service injeta o bean]
```

## Passo a passo

### 1. Dependências

```xml
<properties>
    <mapstruct.version>1.6.3</mapstruct.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${mapstruct.version}</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${mapstruct.version}</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

> [!IMPORTANT]
> Com [Lombok](../dependencias/lombok/lombok.md), declare nos `annotationProcessorPaths`, nesta ordem: `lombok`, `mapstruct-processor` e `lombok-mapstruct-binding`.

### 2. Entidade e DTOs

São os mesmos do [guia de DTO](dto.md): `Employee`, `Department`, `EmployeeRequest`, `EmployeeUpdateRequest` e `EmployeeResponse`.

### 3. Mapper

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.ERROR)
public interface EmployeeMapper {

    @Mapping(source = "department.name", target = "departmentName")
    EmployeeResponse toResponse(Employee employee);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "password", ignore = true)
    @Mapping(target = "department", ignore = true)
    Employee toEntity(EmployeeRequest request);
}
```

`unmappedTargetPolicy = ReportingPolicy.ERROR` faz a **compilação falhar** se um campo de destino ficar esquecido.

### 4. Use no service

```java
@Service
public class EmployeeService {

    private final EmployeeRepository repository;
    private final DepartmentRepository departments;
    private final EmployeeMapper mapper;
    private final PasswordEncoder passwordEncoder;

    public EmployeeService(EmployeeRepository repository, DepartmentRepository departments,
                           EmployeeMapper mapper, PasswordEncoder passwordEncoder) {
        this.repository = repository;
        this.departments = departments;
        this.mapper = mapper;
        this.passwordEncoder = passwordEncoder;
    }

    @Transactional
    public EmployeeResponse create(EmployeeRequest request) {
        Employee employee = mapper.toEntity(request);
        employee.setDepartment(departments.findById(request.departmentId())
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND)));
        employee.setPassword(passwordEncoder.encode(request.password()));
        return mapper.toResponse(repository.save(employee));
    }
}
```

## Recursos do @Mapping

| Recurso | Exemplo | Para que serve |
|---|---|---|
| `source` / `target` | `source = "name", target = "nome"` | Nomes diferentes |
| `ignore` | `target = "id", ignore = true` | Não copiar |
| `constant` | `target = "status", constant = "ATIVO"` | Valor fixo |
| `dateFormat` | `target = "admissao", source = "hiredAt", dateFormat = "dd/MM/yyyy"` | Data para texto |
| `expression` | `expression = "java(e.getName().toUpperCase())"` | Java dentro da anotação (use pouco) |

### Método próprio dentro do mapper

```java
default String mascararEmail(String email) {
    return email == null ? null : email.replaceAll("(?<=.{2}).(?=.*@)", "*");
}

@Mapping(target = "email", source = "email", qualifiedByName = "mascara")
```

Para usar o `qualifiedByName`, anote o método com `@Named("mascara")`.

## Objetos aninhados e listas

```java
@Mapper(componentModel = "spring", uses = EmployeeMapper.class)
public interface DepartmentMapper {

    DepartmentResponse toResponse(Department department);   // usa toSummary para cada funcionário

    List<DepartmentResponse> toResponseList(List<Department> departments);
}
```

`uses` diz quais outros mappers podem ser chamados. Para este exemplo, o `EmployeeMapper` precisa ter `EmployeeSummary toSummary(Employee employee)`.

##  Atualização: PUT e PATCH

```java
// PUT: substitui os campos
@Mapping(target = "id", ignore = true)
@Mapping(target = "password", ignore = true)
@Mapping(target = "department", ignore = true)
void update(EmployeeUpdateRequest request, @MappingTarget Employee employee);

// PATCH: ignora o que vier null
@BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
@Mapping(target = "id", ignore = true)
@Mapping(target = "password", ignore = true)
@Mapping(target = "department", ignore = true)
void patch(EmployeePatchRequest request, @MappingTarget Employee employee);
```

##  Testando o mapper

```java
class EmployeeMapperTest {

    private final EmployeeMapper mapper = Mappers.getMapper(EmployeeMapper.class);

    @Test
    void naoCopiaSenhaNaEntrada() {
        var request = new EmployeeRequest("Ana", "ana@exemplo.com", "senha1234",
                new BigDecimal("5000"), 1L);

        Employee employee = mapper.toEntity(request);

        assertEquals("Ana", employee.getName());
        assertNull(employee.getPassword());
    }
}
```

Esse teste vale para mappers sem `uses`. Com dependências, suba o contexto do Spring.

##  Erros comuns

| Erro | Causa | Solução |
|---|---|---|
| Bean do mapper não encontrado | Faltou `componentModel = "spring"` ou recompilar | Ajustar e rodar `mvn clean compile` |
| `Unmapped target property` | Campo sem origem | Mapear ou usar `ignore` |
| Getters não encontrados com Lombok | Ordem dos processadores | Seguir a ordem acima |
| `LazyInitializationException` | Mapear fora da transação | Mapear no service com `@Transactional` |

##  Boas práticas

- [x] Usar `unmappedTargetPolicy = ReportingPolicy.ERROR`
- [x] Ignorar `id` e campos sensíveis de forma explícita
- [x] Deixar regra de negócio no service, não no mapper
- [x] Abrir o código gerado em `target/generated-sources/annotations`

##  Referências

- [MapStruct: documentação oficial](https://mapstruct.org/documentation/stable/reference/html/)
- [Guia de DTO](dto.md)

## Por dentro do código gerado

Para o `toResponse`, o MapStruct escreve algo parecido com isto (simplificado):

```java
public EmployeeResponse toResponse(Employee employee) {
    if (employee == null) return null;
    String departmentName = employee.getDepartment() == null
            ? null : employee.getDepartment().getName();
    return new EmployeeResponse(employee.getId(), employee.getName(),
            employee.getEmail(), departmentName);
}
```

É Java comum: sem reflexão, e dá para depurar.

## Convertendo enums

```java
enum StatusEntidade { ATIVO, INATIVO }
enum StatusDto { ATIVO, DESLIGADO }

@ValueMapping(source = "INATIVO", target = "DESLIGADO")
StatusDto converter(StatusEntidade status);
```

## Várias origens

```java
@Mapping(target = "departmentName", source = "department.name")
@Mapping(target = "id", source = "employee.id")
@Mapping(target = "name", source = "employee.name")
@Mapping(target = "email", source = "employee.email")
EmployeeResponse juntar(Employee employee, Department department);
```

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />