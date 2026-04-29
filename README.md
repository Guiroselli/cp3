# FIAP - Dynamic Programming | Checkpoint 2

Entrega base para o checkpoint em grupo sobre **recursão, memoização e grafos ponderados**.

## Integrantes

Preencher antes da entrega final:

| Nome completo | RA |
| --- | --- |
| Integrante 1 | RA 1 |
| Integrante 2 | RA 2 |
| Integrante 3 | RA 3 |
| Integrante 4 | RA 4 |

Disciplina: **FIAP - Dynamic Programming**  
Checkpoint: **Checkpoint 2 - Em grupo**

## Arquivos principais

- `notebook.ipynb`: notebook com a modelagem dos grafos, algoritmos recursivos, análise de desempenho e visualização.
- `README.md`: identificação do grupo, contexto da entrega e instruções de execução.

## Considerações e hipóteses adotadas

- Os grafos foram modelados como **não direcionados**, porque o recorte adotado assume deslocamento possível nos dois sentidos entre estações consecutivas.
- Os pesos das arestas representam **tempo/custo aproximado em minutos**.
- O fator horário segue exatamente as faixas do enunciado e é aplicado como multiplicador sobre os pesos das arestas.
- Como o multiplicador horário é global, ele muda o custo total das rotas, mas pode não alterar a ordem das melhores rotas. Isso foi registrado no notebook como limitação da modelagem.
- As coordenadas usadas no Folium são **aproximações compatíveis com o mapa real** e podem ser refinadas pelo grupo, se desejado.

## Como executar

1. Instale **Python 3.10+**.
2. Instale as dependências necessárias:

```bash
pip install folium pandas matplotlib
```

3. Abra `notebook.ipynb` no **Jupyter Notebook** ou **JupyterLab**.
4. Atualize a seção de identificação do grupo.
5. Ajuste `HORARIO_PARTIDA`, se quiser testar outros cenários.
6. Execute todas as células e mantenha os outputs visíveis antes de subir para o GitHub.

## Estrutura esperada da entrega

```text
Checkpoint_2_em_grupo/
├── notebook.ipynb
└── README.md
```

## Checklist final

- Preencher nomes e RAs de todos os integrantes.
- Confirmar que o notebook abre sem erro.
- Executar todas as células.
- Verificar a tabela e os gráficos de desempenho com e sem memoização.
- Verificar a geração dos mapas com as rotas destacadas.
- Publicar o repositório como **público** no GitHub.

## Aviso importante

Segundo o enunciado, trabalhos sem identificação completa do grupo podem receber **nota zero**. Antes da entrega, revisem o `README.md` e a primeira seção do notebook.
