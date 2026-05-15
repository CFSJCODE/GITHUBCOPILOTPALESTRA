WORKSPACE INSTRUCTIONS — SocOps (resumido)

Checklist obrigatório (antes de abrir PR):
- Lint: rodar verificações de estilo (se configurado): `cd socops && ./mvnw spotless:check` (ou use seu linter)
- Build: `cd socops && ./mvnw clean package`
- Test: `cd socops && ./mvnw test`

Rápido para começar
- Requisitos: Java 21 e internet para dependências.
- Build e run:

```bash
cd socops
./mvnw clean package
./mvnw spring-boot:run
```

- A aplicação fica em http://localhost:8080

Arquivos principais
- `socops/src/main/resources/templates/game.html`
- `socops/src/main/java/com/socops/web/BingoRestController.java`
- `socops/src/main/java/com/socops/service/BoardAssembler.java`
- `socops/src/main/java/com/socops/data/IcebreakerPrompts.java`

Dicas rápidas
- Hot-reload: Spring DevTools ativo.
- Compilar sem testes: `./mvnw -DskipTests package`.

Links úteis
- README: [README.md](README.md)
- Tour rápido: [WELCOME.md](WELCOME.md)

Pronto para contribuir — bom trabalho!
