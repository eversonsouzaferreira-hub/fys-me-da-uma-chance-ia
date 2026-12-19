# Arquitetura conceitual

## Visão geral

```text
Pessoa participante
       |
       v
Interface de campanha
       |
       v
Agente FYS Experimentador
       |
       +----> Base de conhecimento oficial
       |
       +----> Roteiro de pesquisa conversacional
       |
       v
Registro estruturado de feedback
       |
       v
Análise exploratória / Dashboard
       |
       v
Equipe de marketing
```

## Componentes

1. **Interface:** página de demonstração que apresenta o conceito e simula uma conversa.
2. **Agente:** modelo de linguagem instruído por um prompt com papel, objetivo, tom, fluxo e limites.
3. **Base de conhecimento:** documento com informações públicas do site oficial, fonte e data de consulta.
4. **Estruturação de feedback:** conversão da resposta em campos como produto, nota, elogios, pontos de atenção e sugestão. A pessoa deve poder corrigir o resumo.
5. **Análise:** agrupamento exploratório de temas recorrentes. A IA não deve apresentar frequências ou percentuais sem dados válidos e rastreáveis.

## Fluxo de dados recomendado para uma versão real

- Separar dados de identificação das respostas da pesquisa.
- Coletar apenas dados necessários.
- Registrar finalidade e consentimentos.
- Restringir acesso aos dados.
- Definir prazo de retenção e descarte.
- Permitir revisão humana das análises.

## Estado atual

Este repositório contém documentação e uma interface HTML demonstrativa. Não há API, banco de dados, autenticação, pagamento ou envio de produtos implementados.
