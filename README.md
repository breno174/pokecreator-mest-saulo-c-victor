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
| `fig2_dragon_stat_profiles.png` | Comparação de perfis de atributos com tipo **água** na configuração final |

Os arquivos são criados no diretório de trabalho do notebook. No Colab, baixe as saídas que quiser guardar antes de encerrar a sessão.

## Notebooks de experimentos anteriores

- [AE_RealNVP_Latente_48_Colab.ipynb](AE_RealNVP_Latente_48_Colab.ipynb): **modelo híbrido em duas etapas**, com autoencoder convolucional e RealNVP condicional nos códigos de 64 valores. Sprites 48×48 em cinza + alfa, tipos separados e reconstruções visíveis antes do flow. A NLL é dos códigos padronizados, não dos pixels. [Versão Python](AE_RealNVP_Latente_48_Colab.py).

- [RealNVP_48_Tipos_Separados_Colab.ipynb](RealNVP_48_Tipos_Separados_Colab.ipynb): experimento de 7 de dezembro de 2026 com RealNVP, CNNs comuns e sprites 48×48 em cinza + alfa. **Um tipo por exemplo:** grass+poison vira dois pares com o mesmo sprite, um grass e outro poison. Os originais são separados em treino/validação/teste antes da expansão. [Versão Python](RealNVP_48_Tipos_Separados_Colab.py).

- [MAF_Autorregressivo_48_Colab.ipynb](MAF_Autorregressivo_48_Colab.ipynb): **nova arquitetura autorregressiva**, Conditional Masked Autoregressive Flow (MAF), com MADEs lineares mascaradas. Sprites 48×48, cinza + alfa; quatro etapas, duas camadas ocultas de 256 unidades por MADE. Não contém o núcleo RealNVP: não usa coupling, squeeze, multiescala, CNN ou FiLM. Reaproveita apenas a preparação dos dados, o treinamento por NLL e os diagnósticos. [Versão Python](MAF_Autorregressivo_48_Colab.py).

- [RealNVP_Multiescala_Colab.ipynb](RealNVP_Multiescala_Colab.ipynb): versão independente solicitada em 6 de dezembro de 2026, com explicação das escalas, CNNs comuns, condicionamento pelos tipos e cinza + alfa. Limite padrão de 200 épocas; use 30 para um teste curto. A arquitetura multiescala já estava presente nas versões anteriores. Execute desde o início em uma sessão Colab com GPU. [Versão Python](RealNVP_Multiescala_Colab.py).

- [Trabalho_DGM_RealNVP.ipynb](Trabalho_DGM_RealNVP.ipynb): versão anterior do RealNVP, com coleta, preparação, separação, treino, geração e diagnósticos.
- [Trabalho_DGM_RealNVP.py](Trabalho_DGM_RealNVP.py): versão equivalente, organizada em células.
- [validate_pokemon_flow.py](validate_pokemon_flow.py): verificação local com API e imagens sintéticas. Verifica funcionamento matemático e integração, não qualidade visual dos Pokémon.

### Experimento com transparência

[Experimento_RealNVP_Transparencia.ipynb](Experimento_RealNVP_Transparencia.ipynb) é uma cópia independente para treinar com **cinza + alfa**, preservando detalhes internos e transparência. A versão em células está em [Experimento_RealNVP_Transparencia.py](Experimento_RealNVP_Transparencia.py). Começa com 30 épocas e resolução 96; pode ser reduzida para 48 na configuração. Execute desde o início em uma sessão separada e treine do zero.

O modelo aprende os dois canais conjuntamente com NLL. A intensidade sob alfa zero é padronizada em zero; a grade vista na galeria é apenas visualização. A opacidade gerada não recebe limiar. Não é treino somente de silhuetas nem exclusão de pixels transparentes da loss. Para comparar com o controle, confira os mesmos originais e conjuntos e iguale as épocas; o BPD dos dois canais não é diretamente comparável ao BPD de um canal. A validação offline está em [validate_transparency_flow.py](validate_transparency_flow.py).

Para validar o novo notebook com os mesmos dados sintéticos, execute `python validate_transparency_flow.py RealNVP_Multiescala_Colab.ipynb`. Esse teste cobre a execução das células, sem medir a qualidade visual aprendida em Pokémon reais.

### Teste autorregressivo 48×48

O notebook MAF treina do zero e mantém o condicionamento pelos tipos. A configuração padrão tem 15.157.248 parâmetros registrados no otimizador e 4.608 coordenadas de Z. Seu orçamento máximo é de 200 épocas com parada antecipada; use 30 para começar. As redes são densas com máscaras causais; não há pesos pré-treinados ou dependência dos outros notebooks. O MAF calcula a NLL em paralelo e resolve a geração na ordem causal. A inversa usa cache exato dos graus da MADE, sem aproximação da transformação. Pode haver maior latência na geração do que no RealNVP.

Execute `python validate_maf_flow.py` para verificar causalidade, inversa com cache contra inversa coordenada a coordenada, jacobiano completo, execução de todas as células com dados sintéticos e ida/inversa/atualização de pesos em 48×48. A qualidade visual com Pokémon reais ainda precisa ser medida no Colab. Referências: [MAF](https://arxiv.org/abs/1705.07057) e [MADE](https://arxiv.org/abs/1502.03509).

A versão registrada em **27 de novembro de 2026** usa um **Conditional Multi-Scale RealNVP com CNNs comuns e FiLM**. Weight normalization está disponível e desligada por padrão. Nessa versão, dados, pesos e resultados ficam na memória da sessão.

### RealNVP com tipos separados

O novo notebook usa uma condição one-hot de 18 posições, com apenas uma posição ativa por exemplo. Na geração, escolha `TYPE_TO_GENERATE = 'grass'` ou outro tipo individual. A arquitetura é RealNVP multiescala com acoplamentos afins, CNNs comuns e FiLM; não depende do notebook MAF. Mantém pré-processamento com dequantização/logit, augmentation no treino, Adam com L2, clipping e os gráficos de estudo. São até 200 épocas, ajustáveis para 30, e o treino começa do zero.

Não há corte de exemplos nem balanceamento por combinação nesta versão: todo original fornece um par por tipo. O split aleatório 80/10/10 ocorre antes da expansão, e todas as variantes de um Pokémon ficam com ele. As tabelas distinguem Pokémon únicos, pares por tipo e exemplos com augmentation. O diagnóstico de tipo trocado exclui todos os tipos originais do Pokémon; poison não é considerado errado para grass+poison. O teste `python validate_single_type_flow.py` verifica essas regras e a execução offline do notebook; a qualidade visual com dados reais ainda precisa ser avaliada no Colab.

## Registros do estudo

### Autoencoder e flow latente

O notebook híbrido treina primeiro um AE determinístico com CNNs comuns. Sua perda combina L1 do cinza no primeiro plano e BCE do alfa balanceada entre regiões opacas e transparentes. Os pixels são divididos por 255, sem dequantização ou logit de pixels. O AE usa os originais e suas variantes; só depois de congelá-lo os códigos são repetidos pelos tipos individuais dos Pokémon.

O segundo estágio padroniza os códigos usando apenas o treino e ajusta um RealNVP com seis acoplamentos afins parametrizados por MLPs. Na geração, z normal passa pela inversa do flow, pela despadronização e pelo decoder. O AE tem 861.666 parâmetros e o flow 261.888 na configuração 48×48/64. Os limites são 150 épocas do AE e 200 do flow, com parada antecipada independente. As reconstruções devem ser inspecionadas antes de atribuir defeitos ao flow. Não há garantia de tempo de treino ou qualidade visual.

Somente o flow nos códigos é invertível e possui NLL exata; o conjunto AE + flow não fornece verossimilhança exata dos pixels. O notebook inclui gráficos das duas perdas, reconstruções, mesmos z entre tipos, avaliação de rótulos, histogramas e perturbações locais. Em sigma zero retorna à reconstrução do AE, não exatamente à imagem original. O teste `python validate_latent_ae_flow.py` verifica as duas etapas com dados sintéticos, congelamento do AE, separação dos dados, padronização só no treino, jacobiano e a configuração real 48×48/64. A geração real no Colab ainda precisa ser avaliada. Referências relacionadas: [Probabilistic Autoencoder](https://arxiv.org/abs/2006.05479) e [Generative Latent Flow](https://arxiv.org/abs/1905.10485).

| Registro | Conteúdo |
|---|---|
| [Arquiteturas utilizadas](docs/arquiteturas.md) | Histórico das implementações, configuração atual, diferenças entre mudanças arquiteturais e mudanças de treinamento e situação dos diagramas. |
| [Hipóteses e experimentos](docs/hipoteses.md) | Explicações ainda em investigação, evidências disponíveis e experimentos para testá-las separadamente. |
| [Plano C de supervisão estrutural](docs/plano_c.md) | Proposta separada com silhuetas, partes e pontos-chave, anotações necessárias e condicionamento espacial do RealNVP. |

O exercício [Normalizing_Flow_Condicional_Iris.ipynb](Normalizing_Flow_Condicional_Iris.ipynb) é uma referência didática anterior; seus resultados não são resultados da geração de sprites.

## Como interpretar os registros

O código local confirma a implementação atual. O histórico e os resultados visuais foram registrados a partir da conversa e das capturas fornecidas pelo usuário. Não há checkpoints e configurações completos para reconstruir cada execução antiga. Datas de documentação não devem ser interpretadas como datas de todos os experimentos.

Para comparar novas alterações, mantenha os mesmos conjuntos de originais, preparação e sementes; registre também parâmetros, passos de otimização e tempo de treino. Uma imagem gerada, um histograma de Z ou o BPD isolado não comprovam aprendizagem de anatomia.
