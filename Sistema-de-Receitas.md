# 5. Sistema de Receitas

[← Voltar para a Home](Home)

Entidade central da plataforma. Campos de uma receita: nome, descrição, imagem, ingredientes, quantidades, número de porções, modo de preparo, tempo de preparo, dificuldade, tipo de refeição, método de preparo, ocasião, perfil alimentar, informações nutricionais, vídeo, dicas do chef, erros comuns, indicação de ponto de preparo, autor e restaurante relacionado (quando aplicável).

- **Dicas do chef / erros comuns** — pela definição do 2.1.3, isso não é um campo da receita, é uma **relação many-to-many** entre receita e chefs (qualquer chef pode postar dica em qualquer receita). Modelar como campo direto vai travar isso — precisa ser uma tabela associativa separada.
- **Modo de preparo** — pela 2.1.3, não é um texto corrido, é uma **lista estruturada de passos**, cada um com texto (podendo ser longo) + imagem opcional. Vale deixar isso explícito no modelo, senão a página da receita (passo a passo com "próximo") não tem como funcionar.
- **Vídeo** — como a hospedagem é própria (self-hosted via S3, ver [08](08-Video-e-Modo-Cozinha)), o campo não é só "link do vídeo", é referência ao arquivo armazenado no S3 + possivelmente marcações de capítulo/timestamp por passo (para o "clicar no Passo 3 pula pro vídeo certo" do 2.1.2).

*Dificuldade*: 🟢 Baixa/Média para o CRUD básico. Aumenta com vídeo, cálculo nutricional automático, ajuste automático de quantidade, recomendações, leitura automática e IA.

> A modelagem detalhada do banco (tabelas, chaves, ENUMs) é discutida e versionada à parte.

---
Próxima página: [Filtros](Filtros)
