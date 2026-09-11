# 8. Vídeo e Modo Cozinha

[← Voltar para a Home](Home)

## Receita em vídeo — arquitetura

Self-hosted confirmado, mas "self-hosted" **não** significa guardar o arquivo no disco do servidor de aplicação. O fluxo correto é:

1. Chef faz upload do vídeo pelo frontend.
2. Backend recebe o arquivo (cuida de autorização e metadados — dono, receita vinculada, título etc. — não do arquivo em si).
3. Backend envia o arquivo para o **S3** (armazenamento de objeto).
4. **CloudFront** (CDN) entrega o vídeo a partir do S3.
5. Frontend consome via player **HTML5 nativo** (`<video>`), sem player de terceiros.

Fluxo resumido:
```
Frontend → Backend → S3 → CloudFront → Frontend
```
(o backend nunca guarda o arquivo em disco próprio, só metadados e autorização). **Este é o fluxo de referência para qualquer diagrama de infraestrutura do projeto** (ver [15 · Arquitetura Recomendada](15-Arquitetura)).

- Isso evita depender de API/iframe do YouTube, das limitações e mudanças de comportamento de um player externo, e evita o problema de integrar vídeo externo ao feed/reels do perfil do chef (2.2.2).
- **Para o protótipo:** não é necessário HLS, múltiplas resoluções ou transcoding desde já — um **MP4 otimizado único** já é suficiente para validar o produto. Isso reduz bastante o escopo inicial de infraestrutura.
- **YouTube:** não é uma origem de vídeo aceita — pode voltar a ser considerado como origem alternativa no futuro, mas não faz parte do MVP nem da arquitetura decidida.
- **Dificuldade:** 🟡 Média para o MP4 direto via S3/CloudFront (caminho recomendado para o protótipo); sobe para 🟠 Média/Alta se já entrar com HLS/transcoding/múltiplas resoluções.

## Modo cozinha

A página de instruções da receita, com passos individuais (ingrediente, instrução, dica, erro comum, ponto de preparo), navegável clicando em "Próximo".  Exige receita estruturada por etapas individuais (ver [05 · Sistema de Receitas](05-Sistema-de-Receitas)). Dificuldade 🟡 Média.

## Outras funções relacionadas

- *"Como saber que está pronto?"*: descrição textual de aparência/textura/aroma, com imagens. Dificuldade 🟢 Baixa.
- *Leitura automática da receita* (Text-to-Speech, ex. Amazon Polly): Dificuldade 🟡 Média.

---
Próxima página: [09 · Comunidade](09-Comunidade)
