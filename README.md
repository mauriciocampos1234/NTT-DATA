### `NTT-DATA`

```md
# NTT-DATA — exercícios Java e sistema bancário

## Visão geral

Repositório de estudos que contém dois projetos Java paralelos sob `java-banco`: um módulo Gradle gerado como aplicação de exemplo e um protótipo bancário orientado a objetos em `java-bank`. Apesar do nome comum, a configuração Gradle inclui apenas o subprojeto `app`; o sistema bancário está em uma pasta irmã e não faz parte dessa compilação multiprojeto.

## Sistema bancário (`java-banco/java-bank`)

O protótipo modela `Conta` como classe abstrata e define `ContaCorrente` e `ContaPoupanca` como especializações. Cada conta guarda número, titular e saldo; a classe-base contém operações de depósito e saque, com validação simples de valor e saldo. `ContaRepository` mantém as contas em uma lista em memória, com inclusão, busca pelo número e listagem. `TransacaoService` implementa transferência entre duas contas e registro de investimento; a aplicação de console em `src/Main/java/Main.java` apresenta as opções e chama as entidades/serviços.

```text
Menu de console
   ├── ContaRepository ── lista em memória de Conta
   ├── Conta / ContaCorrente / ContaPoupanca
   └── TransacaoService ── transferência e investimento
O fluxo cobre criação de contas, depósito, saque, listagem e a chamada de investimento. A opção de transferência no menu está incompleta: identifica a conta de origem, mas não solicita destino/valor nem invoca o serviço. O serviço de investimento apenas debita a conta e não mantém carteira ou registro de investimento. TipoTransacao enumera tipos de operação, mas não está integrado a um histórico; não há persistência de contas ou transações.

A pasta conserva também readme_sistema_bancario.md, documentação anterior cuja descrição de funcionalidades é mais ampla que o fluxo atualmente implementado no menu. O código-fonte é a referência para o estado funcional descrito acima.

Módulo Gradle (java-banco/app)
O módulo app é o template independente criado pelo Gradle: java.banco.App retorna/imprime a saudação padrão e seu teste JUnit verifica que ela não é nula. settings.gradle inclui somente app; o build usa o plugin application, Java toolchain 21, JUnit Jupiter e Guava. Esse módulo ainda não contém regras do sistema bancário.

Tecnologias e organização
Java e orientação a objetos (herança, classe abstrata e enumeração) no protótipo bancário.
Lombok (@Data) para os acessores da classe Conta.
Collections Java para repositório em memória e Scanner para interface de terminal.
Gradle Wrapper e toolchain Java 21 no módulo app; JUnit Jupiter para seu teste de template e Guava como dependência do scaffold.
java-banco/java-bank/src: entidades, enum, repositório, serviço e ponto de entrada do protótipo.
java-banco/app/src/main e src/test: scaffold e teste da aplicação Gradle.
Leitura técnica do escopo
O sistema bancário demonstra regras locais básicas, sem banco de dados, API, autenticação, ledger durável ou isolamento transacional. O saldo reside apenas nos objetos em memória; validação e precisão monetária são simplificadas (double). A opção de transferência incompleta e a divergência entre documentação existente e código atual são importantes para avaliar o nível de maturidade: trata-se de material de estudo, não de uma plataforma bancária pronta para uso corporativo.
