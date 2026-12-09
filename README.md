# PokéCreator

O PokéCreator estuda a geração de novos sprites de Pokémon com um **RealNVP multiescala** treinado do zero em PyTorch. O experimento final usa sprites de **48 × 48 pixels em escala de cinza** e condiciona a geração pelo tipo e pelos seis atributos-base do Pokémon.

O ponto de partida é o [notebook final v4.1](Trabalho_DGM_RealNVP_v4.1_final.ipynb). Ele reúne a coleta de dados, o treinamento, a curva de perda em bits por dimensão (BPD) e as galerias usadas para avaliar o condicionamento.

## Executar no Google Colab

1. Abra [Trabalho_DGM_RealNVP_v4.1_final.ipynb](Trabalho_DGM_RealNVP_v4.1_final.ipynb) pela aba **GitHub** do seletor de notebooks do Colab ou baixe o arquivo e faça o upload.
2. Em **Ambiente de execução → Alterar o tipo de ambiente de execução**, selecione uma **GPU**. O notebook seleciona CUDA quando disponível e pode executar em CPU.
3. Execute as células em ordem, a partir de **Dataset**. A coleta usa a PokéAPI e baixa os sprites para a sessão. É necessário acesso à internet.
4. Em **Treinando o Modelo**, a configuração do experimento usa 50 épocas e lotes de 128. Para verificar o fluxo rapidamente, reduza `EPOCHS` na célula de configuração. Se faltar memória na GPU, reduza `BATCH_SIZE` e execute novamente a partir dessa célula.
5. Depois do treinamento, execute **Investigando a Qualidade do Modelo** para gerar as galerias e o diagnóstico de fragmentação.

Se um import da primeira célula estiver ausente, envie o [requirements.txt](requirements.txt) à raiz da sessão do Colab e execute uma célula com `%pip install -r /content/requirements.txt` antes dos imports.

## Executar localmente

Abra um terminal na raiz do projeto. Use Python 3.10 ou superior e inicie o JupyterLab no mesmo ambiente em que as dependências forem instaladas.

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab
```

**Linux ou macOS**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt jupyterlab
.venv/bin/python -m jupyterlab
```

No JupyterLab, abra `Trabalho_DGM_RealNVP_v4.1_final.ipynb` e execute as células de cima para baixo. O treino completo pode demorar em CPU.

## Dados, geração e resultados

- **Dados.** O notebook reúne sprites e metadados da PokéAPI. A divisão entre treino e validação é feita antes de expandir Pokémon de dois tipos em um exemplo por tipo. Os atributos são padronizados com as estatísticas do treino.
- **Geração.** Nas células finais, altere `selected_types` para montar uma matriz de tipos ou `fixed_type` para comparar perfis de atributos sob o mesmo tipo. A comparação de perfis usa `noise_mode="shared"` para manter o ruído de amostragem fixo.
- **Resultados.** O notebook anexado registra **2,4869 BPD** de validação na época 50. Uma nova execução treina novamente a partir da coleta e pode produzir valores diferentes. A galeria permite inspecionar a qualidade visual separadamente da perda.

| Saída da execução | Conteúdo |
| --- | --- |
| `pokemon_sprites/` | Cache local dos sprites baixados |
| `best_conditional_realnvp.pt` | Pesos da melhor época pelo BPD de validação. O notebook os carrega para gerar as galerias |
| `fig1_type_combination_matrix.png` | Matriz de combinações de tipos |
| `fig2_dragon_stat_profiles.png` | Comparação de perfis de atributos na configuração final |

Os arquivos são criados no diretório de trabalho do notebook. No Colab, baixe as saídas que quiser guardar antes de encerrar a sessão.
