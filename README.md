# HashLib — Sistema de Indexação de Biblioteca Digital

Projeto acadêmico desenvolvido em Java para estudar e comparar estratégias de indexação de livros utilizando Tabelas Hash implementadas manualmente.

## Sobre o projeto

O HashLib utiliza o ISBN como chave para armazenar, localizar e remover livros de um acervo carregado a partir de um arquivo CSV.

O objetivo é comparar diferentes funções hash e métodos de tratamento de colisões, observando como cada combinação afeta a distribuição dos registros e o desempenho das operações.

A implementação da tabela hash, das funções hash e das estratégias de colisão é própria. O projeto não utiliza estruturas hash prontas da linguagem, como `HashMap` ou `Hashtable`, nem o método `hashCode()` para construir o índice.

## Funcionalidades

- Leitura de livros a partir de arquivo CSV.
- Inserção de registros em uma tabela hash.
- Busca de livros pelo ISBN.
- Remoção de livros pelo ISBN.
- Consulta de estatísticas da tabela.
- Execução automática de seis cenários experimentais.
- Medição de colisões, fator de carga e tempos médios de operações.
- Realização de buscas com ISBNs existentes e inexistentes.
- Exportação de resultados em arquivos TXT e CSV.
- Menu interativo para testar buscas, remoções e estatísticas.

## Estratégias implementadas

### Funções Hash

1. **Divisão em base 11:** interpreta os símbolos numéricos do ISBN como dígitos em base 11 e calcula o resto da divisão pelo tamanho da tabela.

2. **Dobramento:** divide o ISBN em grupos consecutivos de até três símbolos, interpreta cada grupo em base 11, soma os valores e aplica o módulo do tamanho da tabela.

3. **Polinomial em base 31:** percorre os símbolos do ISBN, atualizando o acumulador pela multiplicação por 31 e pela soma do valor do próximo símbolo.

### Tratamento de colisões

- **Sondagem Linear:** procura posições seguintes da tabela até encontrar uma posição adequada.

  `p(k, i) = (h(k) + i) mod m`

- **Teste Quadrático:** utiliza o quadrado do número de tentativas como deslocamento.

  `p(k, i) = (h(k) + i²) mod m`

A tabela utiliza endereçamento aberto. Na remoção, uma lápide (*tombstone*) marca a posição excluída para que a sequência de busca dos demais registros continue válida.

## Cenários experimentais

O programa executa as seis combinações:

| Função Hash | Tratamento de colisões |
|---|---|
| Divisão em base 11 | Sondagem linear |
| Divisão em base 11 | Teste quadrático |
| Dobramento | Sondagem linear |
| Dobramento | Teste quadrático |
| Polinomial em base 31 | Sondagem linear |
| Polinomial em base 31 | Teste quadrático |

Em cada cenário, são realizadas 50 buscas por ISBNs existentes e 20 buscas por ISBNs inexistentes.

Também são medidos os tempos médios de inserção, busca e remoção, a quantidade de colisões e o fator de carga.

O fator de carga é calculado por:

`λ = n / m`

Em que `n` representa a quantidade de registros armazenados e `m` representa o tamanho da tabela.

## Base de dados

O arquivo utilizado está localizado em `dados/livros.csv` e contém as seguintes colunas:

`ISBN,TITULO,AUTOR,ANO`

A base que acompanha o projeto contém 1.000 registros e 1.000 ISBNs distintos.

## Tecnologias utilizadas

- Java 11 ou superior.
- Estruturas de Dados.
- Tabelas Hash.
- Manipulação de arquivos CSV.
- IntelliJ IDEA.

## Como executar no IntelliJ IDEA

1. Abra a pasta principal do projeto no IntelliJ IDEA.
2. Configure um JDK 11 ou superior.
3. Marque a pasta `src` como Sources Root, caso necessário.
4. Abra `src/biblioteca/Main.java`.
5. Crie uma configuração de execução para `biblioteca.Main`.
6. Defina a pasta principal do projeto como Working Directory.
7. Em Program arguments, informe:

```text
dados/livros.csv resultado
```

8. Execute o método `Main.main()`.

Após a execução dos experimentos, o programa perguntará se deseja abrir o menu interativo. Digite `s` para acessar as opções de busca, remoção e estatísticas.

## Arquivos gerados

Os resultados são armazenados na pasta `resultado/`.

| Arquivo | Descrição |
|---|---|
| `relatorio_experimentos.txt` | Resumo dos cenários e resultados. |
| `metricas.csv` | Métricas dos seis cenários. |
| `buscas_existentes.csv` | Registro das buscas positivas. |
| `buscas_inexistentes.csv` | Registro das buscas negativas. |

O projeto também acompanha o relatório acadêmico `RELATORIO_TABELAS_HASH.pdf`.

## Organização das classes

As classes Java estão organizadas em `src/biblioteca/`:

| Classe | Responsabilidade |
|---|---|
| `Main` | Inicializa a aplicação. |
| `Book` | Representa os livros. |
| `CsvReader` | Realiza a leitura do CSV. |
| `ISBNUtils` | Normaliza os ISBNs. |
| `HashFunction` | Interface das funções hash. |
| `DivisionHash` | Implementa a função de divisão. |
| `FoldingHash` | Implementa a função de dobramento. |
| `PolynomialHash` | Implementa a função polinomial. |
| `ProbeStrategy` | Interface dos métodos de colisão. |
| `LinearProbing` | Implementa sondagem linear. |
| `QuadraticProbing` | Implementa teste quadrático. |
| `HashTable` | Implementa as operações da tabela hash. |
| `ExperimentResult` | Armazena os resultados dos experimentos. |
| `ExperimentRunner` | Executa os seis cenários experimentais. |
| `ConsoleMenu` | Disponibiliza o menu interativo. |

## Observações

Os tempos de execução podem variar conforme o processador, a JVM e os processos em execução no computador.

Por isso, a comparação deve considerar não apenas o tempo, mas também a quantidade de colisões, as sondagens e a distribuição dos índices.

---

**HashLib — Indexação eficiente, análise de desempenho e estruturas de dados em Java.**
