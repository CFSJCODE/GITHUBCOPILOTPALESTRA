🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

## Social Bingo for real-world connection

Soc Ops transforma encontros presenciais em uma experiência divertida e memorável: jogue um bingo social, conheça outras pessoas do grupo e marque uma linha ao responder perguntas que realmente geram conversa.

- 🎯 Ideal para workshops, eventos de integração e encontros sociais.
- 🧠 Combina prompts de icebreaker com um jogo de tabuleiro dinâmico.
- 🚀 Projetado para aprendizado prático em desenvolvimento de software e experiência do usuário.

> **Experimente localmente:** construa, rode e abra `http://localhost:8080`.

---

## 🚀 Comece rápido

```bash
cd socops
./mvnw clean package
./mvnw spring-boot:run
```

Abra: `http://localhost:8080`

---

## ⭐ Funcionalidades principais

- Geração de tabuleiro Bingo com prompts aleatórios
- API REST simples para pedir um novo cartão
- Interface HTML leve usando Thymeleaf
- Build e testes automatizados com Maven
- Lint e estilo com Spotless + Checkstyle

---

## 🧪 Senhas de desenvolvimento

```bash
cd socops
./mvnw clean package
./mvnw test
./mvnw spotless:apply
./mvnw verify
```

---

## 📚 Aprenda e contribua

- 📘 **Guia do workshop:** [workshop/GUIDE.md](workshop/GUIDE.md)
- 🔧 Explore o código:
  - `socops/src/main/java/com/socops/web/BingoRestController.java`
  - `socops/src/main/java/com/socops/service/BoardAssembler.java`
  - `socops/src/main/java/com/socops/data/IcebreakerPrompts.java`
  - `socops/src/main/resources/templates/game.html`
- 📝 Leia `WELCOME.md` para um tour rápido do workspace.

---

## 📌 Sobre este repo

Este projeto também serve como base para um workshop hands-on de design e desenvolvimento, com guias passo a passo para criar experiências de frontend, APIs e agentes inteligentes.

> A integração com GitHub Pages é usada para deploy automático ao enviar mudanças para a branch `main`.
