# Atividade Teórica: Regra de Negócio no BD versus na Aplicação

**Aluno(s):** Guilherme Somenzari; Janielly Ramires; Maria Clara Marques; Caroline Jimenez; João Victor Oliveira
**Turma:** Banco de Dados 2026
**Data:** 19/08/2026
**Repositório Git:** https://github.com/maria36774689-m/atividade-regra-negocio-grupo-10.git

## Resumo Executivo

Este trabalho discute onde as regras de negócio de um sistema de vendas devem ser implementadas: no banco de dados, na aplicação, ou em ambos. Regras de negócio são as condições que um sistema precisa respeitar para que os dados continuem íntegros e representem corretamente a realidade que o software modela — por exemplo, impedir a venda sem estoque, exigir idade mínima para cadastro, garantir que um CPF não se repita entre clientes, ou limitar pedidos em aberto por cliente. A posição do grupo é a de que não existe uma resposta única e definitiva: regras estruturais, ligadas à integridade dos dados, devem residir no banco de dados, enquanto regras de negócio propriamente ditas, sujeitas a mudanças frequentes e a lógica de processo, pertencem à aplicação. A combinação das duas camadas, com responsabilidades bem definidas, é o que garante consistência, segurança e flexibilidade ao mesmo tempo.

## 1. Desenvolvimento Teórico

### 1.1 O que é regra de negócio?

Regra de negócio é uma condição, restrição ou política que define como os dados e os processos de uma organização devem se comportar para que o sistema reflita corretamente as necessidades do negócio. Ela expressa um requisito funcional derivado da realidade operacional da empresa — não é uma característica técnica do banco de dados nem da aplicação, mas uma exigência do domínio que o software precisa fazer cumprir.

É útil classificar as regras em dois grandes grupos:

- **Regras estruturais ou de integridade de dados**: são regras que garantem a consistência básica dos dados, independentemente de quem os acesse ou modifique. Exemplos: CPF deve ser único por cliente; um pedido deve estar associado a um cliente existente; um campo obrigatório não pode ficar vazio. Essas regras tendem a ser estáveis ao longo do tempo e são, em geral, regras de integridade referencial, unicidade e obrigatoriedade — pertencem, de forma praticamente obrigatória, ao banco de dados, pois é ele quem efetivamente armazena e protege o dado, não importa por qual caminho ele chegue até ali.
- **Regras de negócio propriamente ditas**: envolvem lógica de processo, cálculos, fluxos de trabalho e políticas que podem mudar conforme decisões estratégicas da empresa. Exemplos: não permitir venda sem estoque disponível (pode envolver reservas, backorder, tolerância de estoque negativo temporário); idade mínima de 18 anos para cadastro (pode variar por país ou tipo de produto); um cliente não pode ter dois pedidos em aberto (pode depender do tipo de cliente ou canal de venda). Essas regras são tipicamente tratadas na aplicação, na camada de serviço, porque exigem lógica mais rica, mensagens de erro contextualizadas, integração com outras regras de negócio e maior liberdade para evoluir.

A linha entre os dois grupos nem sempre é rígida — "CPF único" é claramente estrutural, mas "não permitir venda sem estoque" tem uma faceta estrutural (não permitir estoque negativo no banco) e uma faceta de processo (como o sistema se comporta quando o estoque está baixo, se permite reserva, etc.).

### 1.2 Regras no banco de dados

O banco de dados oferece diversos mecanismos para impor regras diretamente sobre os dados:

- **Constraints CHECK**: validam condições sobre valores de colunas, por exemplo, `CHECK (idade >= 18)` ou `CHECK (quantidade_estoque >= 0)`.
- **FOREIGN KEY**: garante integridade referencial, impedindo que um pedido referencie um cliente inexistente.
- **UNIQUE**: garante unicidade, como no caso do CPF do cliente.
- **Triggers (gatilhos)**: executam lógica automaticamente antes ou depois de operações de INSERT, UPDATE ou DELETE, úteis para regras mais complexas que envolvem múltiplas tabelas, como impedir a criação de um segundo pedido em aberto para o mesmo cliente.
- **Stored procedures**: encapsulam lógica de negócio dentro do banco, podendo ser chamadas por qualquer aplicação cliente.
- **Transações ACID**: garantem que operações compostas por múltiplos passos (por exemplo, debitar estoque e criar pedido) sejam atômicas, consistentes, isoladas e duráveis, evitando estados intermediários inválidos mesmo em caso de falha.

**Vantagens:**

1. **Consistência garantida na origem**: a regra é aplicada não importa qual aplicação, script ou usuário acesse o banco diretamente, eliminando o risco de bypass.
2. **Centralização**: em cenários com múltiplos sistemas clientes (ERP, e-commerce, aplicativo mobile), a regra só precisa ser escrita uma vez.

**Desvantagens:**

1. **Menor flexibilidade e manutenção mais difícil**: alterar uma trigger ou stored procedure normalmente exige migração de banco, testes específicos e, em muitos casos, conhecimento mais especializado (SQL procedural) do que a equipe de desenvolvimento aplicacional domina no dia a dia.
2. **Mensagens de erro pouco amigáveis e menor portabilidade**: erros de banco costumam ser técnicos e difíceis de traduzir para o usuário final; além disso, a sintaxe de triggers e procedures varia entre SGBDs (PostgreSQL, MySQL, SQL Server), dificultando a portabilidade do sistema.

### 1.3 Regras na aplicação

A aplicação pode implementar regras de negócio na camada de validação de entrada (formulários, APIs) e, principalmente, na camada de serviço, onde a lógica de negócio é orquestrada.

**Vantagens:**

1. **Flexibilidade e velocidade de mudança**: alterar uma regra de negócio na aplicação costuma ser mais simples — trocar uma condição em código, publicar uma nova versão — sem necessidade de alterar o esquema do banco.
2. **Mensagens de erro ricas e contextualizadas**: a aplicação pode validar dados antes de qualquer operação custosa no banco, retornando mensagens claras ao usuário e reduzindo o número de idas e vindas ao banco de dados.

**Desvantagens:**

1. **Risco de inconsistência entre múltiplos pontos de acesso**: se existir mais de uma aplicação (ou um acesso direto ao banco, um script de importação em lote, uma integração externa) que não passe pela mesma camada de serviço, a regra pode ser burlada.
2. **Dependência da disciplina da equipe**: regras implementadas apenas em código dependem de que todos os desenvolvedores lembrem de aplicá-las consistentemente em cada novo ponto de entrada do sistema, o que aumenta o risco de duplicação ou esquecimento.

### 1.4 Comparativo BD x Aplicação

| Critério | Banco de Dados | Aplicação |
|---|---|---|
| Consistência | Alta — aplicada a qualquer acesso | Depende de todos os acessos passarem pela mesma camada |
| Segurança | Alta — dado protegido na origem | Vulnerável a acessos diretos ao banco |
| Performance | Boa para validações simples; overhead em triggers complexas | Boa, mas pode gerar idas e vindas extras ao banco |
| Manutenção | Mais rígida, exige migração e conhecimento de SQL procedural | Mais ágil, acompanha o ciclo de deploy da aplicação |
| Portabilidade | Baixa — sintaxe específica do SGBD | Alta — lógica independente do SGBD |
| Controle central da regra | Único ponto de verdade para múltiplos clientes | Único ponto de verdade apenas se houver camada de serviço compartilhada |

### 1.5 Análise crítica: qual a melhor opção?

Não existe uma opção vencedora absoluta — a escolha depende do tipo de regra e do cenário de uso do sistema:

- **Sistema acessado por múltiplas aplicações e clientes diferentes** (ex.: ERP, app mobile e integração B2B acessando o mesmo banco): regras estruturais devem estar no banco, pois é o único ponto que todos os clientes compartilham. Confiar apenas na aplicação nesse cenário significa duplicar a regra em cada cliente, com alto risco de divergência.
- **Dados sensíveis ou com exigência legal/fiscal** (ex.: unicidade de CPF, valores mínimos de nota fiscal): o banco deve reforçar essas regras via constraints, transações e, quando necessário, triggers, já que falhas de conformidade têm consequências jurídicas e não podem depender apenas da disciplina do time de desenvolvimento.
- **Regras que mudam com frequência no negócio** (ex.: política de desconto, regras de fidelidade, fluxo de aprovação de pedido): a aplicação é o lugar correto, pois oferece agilidade para alterar a lógica sem impactar o esquema do banco.
- **Protótipos e sistemas com equipe pequena e prazo curto**: nesse cenário, concentrar regras na aplicação costuma ser mais produtivo, pois reduz a curva de aprendizado de SQL procedural e acelera iterações; ainda assim, restrições básicas de integridade (chaves primárias, estrangeiras, NOT NULL) devem sempre existir no banco como rede de segurança mínima, mesmo em protótipos.

### 1.6 A questão do dono da regra

Quando uma regra existe **somente na aplicação**, o banco de dados fica vulnerável a qualquer acesso que não passe por essa aplicação — um script de manutenção, uma migração de dados, uma segunda aplicação ou até uma consulta manual de um administrador podem inserir dados inconsistentes sem que ninguém perceba, porque o banco, isoladamente, aceitaria esses dados.

Quando a regra existe **somente no banco de dados**, a aplicação perde a capacidade de antecipar o erro: o usuário só descobre que violou uma regra quando a operação já foi tentada e o banco a rejeitou, o que costuma gerar mensagens técnicas pouco amigáveis e uma experiência de uso pior.

O cenário mais arriscado é quando **cada sistema duplica a regra de formas diferentes** — por exemplo, um app mobile valida idade mínima de 18 anos, mas o sistema web valida 16, e o banco não valida nada. Nesse caso, não existe um "dono" real da regra: o comportamento do sistema passa a depender de qual caminho foi usado para inserir o dado, e a consistência do negócio se perde. Por isso, a recomendação técnica é sempre ter um "dono" claro para cada regra: constraints e integridade referencial pertencem ao banco; regras de processo pertencem à aplicação, idealmente centralizadas em uma única camada de serviço reutilizada por todos os clientes.

## 2. Exemplos e Casos

### 2.1 Exemplo em PostgreSQL (regra no banco de dados)

Cenário: sistema de vendas, garantindo que o CPF seja único, que o estoque nunca fique negativo e que a idade mínima seja respeitada.

```sql
CREATE TABLE cliente (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(120) NOT NULL,
    cpf CHAR(11) NOT NULL UNIQUE,
    data_nascimento DATE NOT NULL,
    CHECK (DATE_PART('year', AGE(data_nascimento)) >= 18)
);

CREATE TABLE produto (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(120) NOT NULL,
    estoque INTEGER NOT NULL CHECK (estoque >= 0)
);

CREATE TABLE pedido (
    id SERIAL PRIMARY KEY,
    cliente_id INTEGER NOT NULL REFERENCES cliente(id),
    status VARCHAR(20) NOT NULL DEFAULT 'aberto'
);

-- Trigger para impedir dois pedidos "aberto" do mesmo cliente
CREATE OR REPLACE FUNCTION checar_pedido_unico()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'aberto' AND EXISTS (
        SELECT 1 FROM pedido
        WHERE cliente_id = NEW.cliente_id AND status = 'aberto'
    ) THEN
        RAISE EXCEPTION 'Cliente já possui um pedido em aberto';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_pedido_unico
BEFORE INSERT ON pedido
FOR EACH ROW EXECUTE FUNCTION checar_pedido_unico();
```

Nesse exemplo, unicidade de CPF, idade mínima e estoque não negativo são garantidos por constraints, enquanto a regra "um cliente não pode ter dois pedidos em aberto" — mais próxima de uma regra de processo, mas com forte exigência de consistência — é reforçada por uma trigger, como camada extra de proteção mesmo que a aplicação já valide isso.

### 2.2 Exemplo de validação na aplicação (pseudocódigo)

```python
class PedidoService:
    def criar_pedido(self, cliente_id, itens):
        cliente = self.cliente_repo.buscar(cliente_id)
        if cliente is None:
            raise ClienteNaoEncontradoError()

        if self.pedido_repo.existe_pedido_aberto(cliente_id):
            raise PedidoJaAbertoError(
                "Você já possui um pedido em aberto. "
                "Finalize-o antes de criar um novo."
            )

        for item in itens:
            produto = self.produto_repo.buscar(item.produto_id)
            if produto.estoque < item.quantidade:
                raise EstoqueInsuficienteError(
                    f"Estoque insuficiente para {produto.nome}"
                )

        pedido = self.pedido_repo.criar(cliente_id, itens)
        self.estoque_service.reservar(itens)
        return pedido
```

Aqui a aplicação antecipa os erros antes de tentar gravar no banco, oferecendo mensagens específicas e amigáveis ao usuário — algo que a camada de banco, sozinha, não consegue fazer com a mesma qualidade.

### 2.3 Caso real: sistema de vendas

Em um sistema de vendas real, com loja física, e-commerce e integração com marketplace, a combinação das duas camadas é essencial: as constraints de CPF único, chave estrangeira e estoque não negativo protegem o banco contra qualquer um dos três canais de venda que tente inserir um dado inconsistente; já a regra de "um cliente não pode ter dois pedidos em aberto" pode variar de comportamento entre o e-commerce (que bloqueia) e o marketplace (que permite, pois cada pedido é tratado como uma venda independente), o que só é possível de flexibilizar corretamente na camada de aplicação de cada canal, mantendo a trigger do banco apenas como rede de segurança mínima e configurável.

## 3. Referências

- SILBERSCHATZ, A.; KORTH, H. F.; SUDARSHAN, S. *Sistema de Banco de Dados*. 7. ed. Rio de Janeiro: Elsevier, 2020.
- ELMASRI, R.; NAVATHE, S. B. *Fundamentals of Database Systems*. 7. ed. Boston: Pearson, 2016.
- Documentação oficial do PostgreSQL — Constraints: https://www.postgresql.org/docs/current/ddl-constraints.html
- Documentação oficial do PostgreSQL — Triggers: https://www.postgresql.org/docs/current/trigger-definition.html
- Documentação oficial do PostgreSQL — Stored Procedures: https://www.postgresql.org/docs/current/sql-createprocedure.html
- FOWLER, M. *Patterns of Enterprise Application Architecture*. Boston: Addison-Wesley, 2002. (Camada de serviço e organização de regras de negócio na aplicação.)

## 4. Conclusões

O estudo deste tema mostrou que a dicotomia "banco de dados versus aplicação" é, na prática, uma falsa escolha: as duas camadas cumprem papéis complementares e não substituíveis. O banco de dados é o guardião final da integridade dos dados e deve reforçar, de forma obrigatória, tudo o que for estrutural — unicidade, integridade referencial, obrigatoriedade e atomicidade de operações compostas. A aplicação, por sua vez, é o lugar correto para regras de negócio dinâmicas, que mudam com o tempo e exigem comunicação clara com o usuário. O maior risco identificado não é escolher "a camada errada", mas sim deixar uma regra sem dono definido, permitindo que ela seja implementada de forma divergente em diferentes pontos do sistema. A principal lição do grupo é que um bom projeto de sistema de vendas trata o banco de dados como a última linha de defesa da consistência, e a aplicação como a primeira linha de comunicação com o usuário — e que definir claramente quem é o "dono" de cada regra é tão importante quanto a regra em si.

## Link do Repositório Git:

https://github.com/maria36774689-m/atividade-regra-negocio-grupo-10.git