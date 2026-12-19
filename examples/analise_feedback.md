# Exemplo de análise de feedback

> Dados inventados exclusivamente para demonstrar o método. Não são dados de consumidores FYS.

## Entradas simuladas

| Produto | Nota | Comentário |
|---|---:|---|
| Limão Siciliano | 8 | Gostei do sabor, mas achei doce |
| Guaraná da Amazônia | 9 | Sabor agradável |
| Laranja-Pera | 7 | Gostei, mas esperava aroma mais intenso |
| Tônica com Limão Siciliano | 8 | Boa experiência, amargor presente |
| Tônica Zero | 8 | Gostei da proposta |

## Síntese exploratória

- Comentários positivos mencionam sabor e experiência geral.
- Pontos de atenção aparecem relacionados à doçura, intensidade de aroma e amargor.
- As notas isoladas não explicam toda a experiência; comentários qualitativos ajudam a contextualizar.

## Recomendações prudentes

1. Coletar mais avaliações com o mesmo roteiro.
2. Separar resultados por produto.
3. Não comparar produtos com base em amostra pequena ou não representativa.
4. Revisar manualmente classificações ambíguas.
5. Não inferir que uma preferência individual represente o mercado.

## Exemplo de saída estruturada

```json
{
  "produto": "Limão Siciliano",
  "nota": 8,
  "elogios": ["sabor"],
  "pontos_atencao": ["percepção de doçura"],
  "confianca_classificacao": "alta",
  "observacao": "Uma opinião individual e fictícia; não generalizar."
}
```
