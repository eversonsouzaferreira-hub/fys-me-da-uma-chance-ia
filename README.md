# FYS — Me Dá uma Chance Aí! 🥤

**Projeto de portfólio: aplicação conceitual de Inteligência Artificial em uma campanha de experimentação e pesquisa de satisfação.**

> Projeto independente, educacional e demonstrativo. Não é uma campanha oficial da FYS ou do Grupo HEINEKEN. Não representa parceria, autorização comercial, distribuição de produtos ou coleta real de dados de consumidores.

## 1. Desafio escolhido

Como uma marca de bebidas pode reduzir a barreira da primeira experimentação, conversar com consumidores e transformar opiniões abertas em informações úteis para marketing?

A proposta simula a campanha **“Me Dá uma Chance Aí!”**, na qual consumidores conheceriam o portfólio FYS e seriam convidados a avaliar os produtos. Um agente de IA apoiaria a apresentação dos produtos, conduziria uma pesquisa conversacional e organizaria os comentários para análise.

## 2. Quem usaria a solução?

- **Consumidores participantes:** pessoas adultas interessadas em conhecer bebidas e compartilhar opiniões.
- **Equipe de marketing:** profissionais que desejam entender preferências, elogios, críticas e intenção declarada de recompra.
- **Equipe de atendimento:** pessoas que precisam responder dúvidas recorrentes sobre os produtos e a dinâmica da campanha.

## 3. Qual problema ela resolve?

Pesquisas tradicionais podem gerar respostas curtas, pouco contextualizadas ou difíceis de organizar. A solução propõe uma conversa guiada, com perguntas consistentes e linguagem natural, para facilitar a participação e estruturar os feedbacks.

O agente não substitui testes sensoriais, pesquisas representativas ou decisões humanas. Ele ajuda a coletar e organizar informações exploratórias.

## 4. Como a IA ajuda?

1. Responde perguntas usando uma base de conhecimento delimitada.
2. Apresenta os produtos sem inventar atributos.
3. Faz perguntas de avaliação sobre sabor, aroma, doçura e experiência geral.
4. Resume comentários em temas positivos, negativos e sugestões.
5. Produz uma síntese exploratória para a equipe de marketing.

## 5. Base de conhecimento utilizada

A base inicial foi construída a partir das informações públicas do site oficial da FYS, consultado em **19/12/2026**: https://www.fys.com.br/

O site apresenta cinco produtos: Refrigerante de Guaraná da Amazônia; Refrigerante de Limão Siciliano; Refrigerante de Laranja-Pera; Água Tônica com toque de Limão Siciliano; Água Tônica com toque de Limão Siciliano Zero.

A comunicação institucional informa 50% menos açúcar para os três refrigerantes em comparação à média de mercado; 45% menos açúcar para a tônica tradicional; e zero açúcar e calorias para a tônica zero. Essas alegações devem manter as ressalvas e não representam análise independente.

Veja `knowledge_base/produtos_fys.md`.

## 6. Exemplo de conversa, resposta ou análise

Exemplo fictício:

**Agente:** Qual aspecto você gostaria de avaliar: sabor, aroma, doçura ou experiência geral?

**Participante:** Gostei do sabor, mas achei um pouco doce.

**Agente:** Obrigado pela sinceridade! O que você mudaria na experiência? Se quiser, dê uma nota de 0 a 10 e explique o motivo.

**Participante:** Nota 8. Gostei do sabor, mas preferiria um pouco menos de doçura.

**Síntese exploratória da IA:** percepção positiva: sabor; ponto de atenção: doçura; nota informada: 8/10; sugestão: investigar a percepção de doçura em outras avaliações.

Essa conversa é ilustrativa e não corresponde a um consumidor real nem a uma avaliação real de qualquer produto FYS.

Mais detalhes: `examples/conversa_simulada.md` e `examples/analise_feedback.md`.

## 7. Possíveis melhorias futuras

- Conectar o agente a uma API de modelo de linguagem.
- Implementar recuperação de informações (RAG) com documentos oficiais aprovados.
- Criar formulário e armazenamento de respostas com consentimento adequado.
- Criar dashboard com indicadores reais, sem misturar dados simulados e coletados.
- Avaliar qualidade das respostas, alucinações e consistência das classificações.
- Realizar testes com participantes adultos e autorização apropriada.
- Integrar automações de atendimento e relatórios.

## 8. Como explorar o projeto

1. Leia este README.
2. Consulte a base de conhecimento.
3. Leia o prompt do agente em `docs/agente_fys.md`.
4. Veja a arquitetura em `docs/arquitetura.md`.
5. Abra `prototype/index.html` no navegador para testar a demonstração local.

O protótipo HTML funciona sem instalação e sem chave de API. As respostas são roteiros demonstrativos, não uma IA conectada.

## 9. Limitações e responsabilidade

- Não existe envio real de kits, cobrança de frete ou cadastro de participantes neste protótipo.
- Não utilizar logotipos, fotografias ou materiais protegidos sem observar as permissões aplicáveis.
- Não afirmar que a campanha é oficial ou aprovada pela FYS/HEINEKEN.
- Não solicitar dados pessoais sensíveis.
- Em uma implementação real, apresentar aviso de privacidade, finalidade, retenção, canal de contato e consentimentos adequados à LGPD.
- Não inferir saúde, perfil sensível ou características pessoais a partir das avaliações.
- Resultados simulados devem ser identificados como fictícios.

## 10. Estrutura do repositório

```text
fys-me-da-uma-chance/
├── README.md
├── docs/
│   ├── agente_fys.md
│   ├── arquitetura.md
│   └── melhorias_futuras.md
├── examples/
│   ├── conversa_simulada.md
│   └── analise_feedback.md
├── knowledge_base/
│   └── produtos_fys.md
└── prototype/
    └── index.html
```

---

**Projeto desenvolvido para fins de estudo de Inteligência Artificial, engenharia de prompts e análise de feedback de consumidores.**