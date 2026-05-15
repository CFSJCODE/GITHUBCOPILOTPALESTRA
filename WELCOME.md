Bem-vindo ao workspace SocOps — Tour rápido

1. Objetivo
- Este projeto é uma aplicação Spring Boot que roda um jogo de Bingo/social icebreaker.

2. Como rodar localmente
- Verifique o Java 21: `java -version` (deve mostrar OpenJDK 21).
- Build e testes: `cd socops && ./mvnw clean package`.
- Iniciar servidor de desenvolvimento: `cd socops && ./mvnw spring-boot:run`.
- Abra no navegador: http://localhost:8080

3. O que explorar
- Frontend: `socops/src/main/resources/templates/game.html` — interface do jogo.
- API REST: `com.socops.web.BingoRestController` — endpoints para gerar tabuleiros.
- Lógica: `com.socops.service.BoardAssembler` — criação dos cards.
- Dados: `com.socops.data.IcebreakerPrompts` — prompts usados no jogo.

4. Dicas rápidas
- Rodar testes: `cd socops && ./mvnw test`.
- Recompilações automáticas: o Spring DevTools está habilitado para desenvolvimento.
- Se quiser abrir em preview do VS Code, use o navegador apontando para `http://localhost:8080`.

5. Próximos passos sugeridos
- Abrir `WELCOME.md` e `README.pt_BR.md` para ajudar outros contribuintes.
- Modificar `templates/game.html` para experimentar a UI.

Divirta-se jogando e explorando o código! :tada:
