# banco-digital

Núcleo de um banco digital (FinTech Nova Era) em Java 21 + Maven: contas, saques, depósitos e transferências,
com encapsulamento, exceções, herança, polimorfismo, interfaces, testes JUnit 5 e jar executável.

## Como usar

```bash
mvn clean verify                                   # compila e roda os 8 testes
java -jar target/banco-digital-1.0-SNAPSHOT.jar    # executa o programa
```

## Estrutura

| Etapa | O que foi feito |
|-------|-----------------|
| 1-2   | Projeto Maven (`br.com.fintech:banco-digital`) e Git com `.gitignore` |
| 3-5   | `Conta`, encapsulamento (`private` + validação) e `SaldoInsuficienteException` |
| 6-8   | `Conta` abstrata, `ContaCorrente`/`ContaPoupanca`, polimorfismo e interface `Tributavel` |
| 9     | Testes JUnit 5 (`ContaCorrenteTest`) |
| 10    | `Cliente` com `equals`/`hashCode`/`toString`, depois convertido em `record` |
| 11    | `TipoTransacao` (enum), `Transacao` (record), extrato e `Banco` com coleções e streams |
| 12    | SOLID: `ContaRepository`, `PoliticaDeTarifa` (Strategy), `TransferenciaService` (injeção de dependência), na branch `feature/transferencias` com merge |
| 13    | `maven-jar-plugin` com `mainClass` no manifest e jar executável |

## Registro de aprendizagem

### Erro 1: `patterns in switch statements are not supported in -source 17`
- **Como resolvi:** o `pom.xml` do arquétipo vem com `maven.compiler.release` 17, mas o `App` da etapa 8 usa `switch` com
  pattern matching (Java 21). Li a mensagem, vi o `-source 17` e subi o release para 21 (commit separado).
- **O que faria diferente:** conferir a versão do JDK (`java -version`) e o `release` do `pom.xml` logo no início e
  rodar `mvn compile` a cada etapa, em vez de acumular várias etapas antes de compilar.

### Erro 2: acentos aparecendo como `?` na saída do programa
- **Como resolvi:** o terminal estava com locale sem UTF-8. Rodei com `LC_ALL=C.UTF-8` e `-Dstdout.encoding=UTF-8`.
  O código estava certo; o problema era a codificação da saída.
- **O que faria diferente:** configurar o locale/encoding do terminal antes de testar programas com acentuação.

### Erro 3
_Espaço para você registrar um erro seu: o que aconteceu, como resolveu e o que faria diferente._
