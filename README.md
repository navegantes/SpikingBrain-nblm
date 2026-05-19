# 🧠 Projeto SpikingBrain: IA Bio-inspirada e Eficiência Extrema
## 1. Contexto e Objetivos
O projeto foca no SpikingBrain, uma família de modelos (7B e 76B) que utiliza mecanismos inspirados no cérebro para superar os gargalos do Transformer tradicional, como o custo computacional quadrático.
Objetivos de Estudo:

    Analisar a atenção híbrida linear para processamento de contextos ultra-longos (até 4M de tokens).
    Avaliar a eficiência do Upcycling, convertendo modelos densos em modelos de Mistura de Especialistas (MoE) com pouco uso de dados.
    Estudar a viabilidade de treinamento em clusters de GPU não-NVIDIA (MetaX).

## 2. Curadoria de Fontes

    SpikingBrain Technical Report: Documento base sobre modelos inspirados no cérebro.
    Qwen2.5 (Checkpoint Base): Modelo original utilizado para a conversão via Continual Pre-training.
    Gated Linear Attention (GLA): Fundamentação para a arquitetura de recorrência de estados.
    FlashAttention-2: Base para as otimizações de kernels customizados no hardware MetaX.

## 3. Engenharia de Prompts e "Cicatrizes"

Durante as sessões com o NotebookLM, testei as seguintes estratégias:

  1. Pergunta Estratégica: "Quais são as principais diferenças entre o SpikingBrain-7B e o 76B?"
      Resposta: O 7B usa hibridização sequencial entre camadas, enquanto o 76B usa hibridização paralela intra-camada e MoE.
  2. Pergunta Estratégica: "Como o esquema de spiking gera economia de energia?"
      Resposta: Ao converter ativações em disparos discretos, as multiplicações de matrizes são substituídas por adições baseadas em eventos.  
  3. Dificuldades (Troubleshooting): Inicialmente, tive dificuldade em entender a "conversão" de modelos densos. Precisei ajustar o prompt para focar na técnica de upcycling de pesos pré-treinados.

Nesta fase, explorei como o NotebookLM interpreta a hibridização:

  1. Prompt de Teste: "Explique a diferença entre hibridização sequencial (7B) e paralela (76B)."
      Aprendizado: No 7B, as camadas de atenção linear e SWA são empilhadas; no 76B, elas processam a entrada em paralelo na mesma camada.
  2. Prompt de Troubleshooting: "Por que o SpikingBrain usa Adaptive Threshold em vez de LIF tradicional?"
      Resposta da IA: O limite adaptativo evita que neurônios fiquem silenciosos ou excessivamente ativos, otimizando a esparsidade sem perder precisão.
  3. Cicatriz: Tive dificuldade inicial em entender o conceito de "Upcycling". Precisei refinar o prompt para: "Como os pesos de um FFN denso são replicados para criar especialistas no MoE?"

## 4. Miniguia de Estudo (Entrega Final)
- ### Resumo Estruturado

O SpikingBrain alcança desempenho comparável a modelos de ponta usando menos de 2% dos dados de pré-treino usuais. Ele combina Atenção Linear (similar à memória humana) com MoE (especialização modular), resultando em um ganho de velocidade de até 100x no TTFT para sequências de 4M de tokens.

- ### Glossário de Conceitos Chave

    - **TTFT (Time to First Token)**: Latência de resposta inicial, que o SpikingBrain mantém quase constante mesmo em contextos longos.
    - **MoE (Mixture-of-Experts)**: Ativação esparsa onde apenas uma fração dos parâmetros (ex: 12B de 76B) é usada por token.
    - **Adaptive Threshold Spiking**: Modelo de neurônio onde o limiar de disparo é dinâmico, evitando que neurônios fiquem saturados ou silenciados. Os neurônios convertem ativações em disparos discretos, reduzindo o consumo de energia em até 97% comparado ao FP16.
    - **Sink Tokens**: 128 tokens aprendíveis que mitigam falhas de atenção e aumentam a flexibilidade da modelagem local.
    - **Bitwise Spike Coding**: Método que expande contagens de disparos em bits binários, reduzindo a comunicação e mantendo a precisão
    - **SWA (Sliding Window Attention)**: Mecanismo que limita a atenção a uma janela local fixa para reduzir a complexidade quadrática.
    - **Zero Communication Overhead (ZeCO)**: Técnica de paralelismo de sequência que elimina gargalos de comunicação em atenção linear.

- ### Prompts Reutilizáveis

    - "Explique como o SpikingBrain utiliza a hibridização para balancear a recuperação global e a eficiência local."
    - "Descreva o papel das bibliotecas MACA e Triton na migração de operadores de CUDA para MetaX."
    - "Compare os esquemas de codificação Binary, Ternary e Bitwise em termos de eficiência temporal."
    - "Resuma os benefícios da arquitetura híbrida de atenção do SpikingBrain para processamento de contextos longos."
    - "Explique o conceito de esparsidade multi-escala (MoE + Spiking) conforme descrito no relatório."
    - "Como a compatibilidade com hardware não-NVIDIA foi garantida através das bibliotecas MACA e Triton?"