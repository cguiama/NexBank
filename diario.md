# Diário de Aprendizado — NexBank

> Conceitos consolidados ao longo do projeto. Anote aqui o que fez sentido, o que te surpreendeu, e o que você não quer esquecer.

---

## Arquitetura

### Dependency Rule (Clean Architecture)
As dependências sempre apontam para dentro.
`Infrastructure` conhece `Domain`, mas `Domain` nunca conhece `Infrastructure`.
Consequência prática: trocar o banco de dados não afeta nenhuma regra de negócio.

### Por que microsserviços distintos?
Cada serviço tem banco próprio, deploy independente, escala independente e falha isolada.
O custo: comunicação por mensagens (RabbitMQ), não por chamadas diretas entre serviços.

### Comunicação entre serviços
Serviços se comunicam por eventos, não por referências.
Ex: `nexbank-transaction` publica `TransactionCreated` → `nexbank-account` consome e atualiza saldo.

### As 4 camadas e suas responsabilidades
- **Domain** — o que é, o que pode acontecer, quais são as regras. Não conhece banco, HTTP, nada.
- **Application** — orquestra o caso de uso. Handlers (MediatR): valida input, chama repositório, dispara eventos.
- **Infrastructure** — faz acontecer de verdade: grava no banco, publica na fila, chama API externa.
- **API** — recebe a requisição HTTP, valida o formato, despacha para o handler. Só isso.

> Controller não sabe que existe banco de dados. Ele só sabe que existe um handler para chamar.

### O Handler é o maestro
O handler não toca nenhum instrumento — ele coordena quem toca.
Fluxo de um caso de uso:
1. Validar o input (FluentValidation)
2. Checar regras de negócio (domínio)
3. Persistir (repositório)
4. Disparar eventos (se houver)
5. Retornar o resultado

### AppService vs Handler (CQRS)
No padrão AppService tradicional, um serviço orquestra vários casos de uso.
Com CQRS + MediatR, cada handler é uma classe com **uma responsabilidade só** — sem herança, sem base class.
Mais fácil de testar, mais fácil de escalar.

---

## Decisões de design do NexBank

### O que não existirá (e por quê)
- **AppServiceBase** → substituído por handlers individuais (MediatR)
- **CrossCutting.Ioc separado** → cada camada registra suas próprias dependências; `Program.cs` orquestra
- **ViewModel** → conceito de MVC. Em API pura, tudo é DTO
- **Services em Application** → com CQRS, não existe "serviço de conta"; existem handlers por caso de uso

### Sobre over-engineering
> "Toda abstração tem um custo. Só vale pagar quando o problema que ela resolve já existe."

Arquiteturas complexas (AppServiceBase, CrossCutting separado) são respostas a problemas reais em sistemas grandes.
Aplicar essas soluções antes do problema existir = over-engineering.
No NexBank: um dev, escopo definido, sem legado — complexidade só quando necessária.

---

## Pendente de anotar
<!-- Use esta seção para colar rascunhos antes de organizar -->
