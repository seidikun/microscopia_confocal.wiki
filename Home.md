Bem-vindo/a à wiki do repositório microscopia_confocal!

A Microscopia confocal é uma técnica imagiológica desenvolvida primariamente por Marvin Minsky, em 1955. Apesar do funcionamento do Microscópio Confocal ser semelhante ao do Microscópio de fluorescência, o primeiro é utilizado para aumentar o contraste da imagem microscópica e construir imagens tridimensionais através da utilização de um orifício de abertura, pinhole, que permite uma grande definição de imagem em amostras mais espessas que o plano focal.

Esta técnica tem vindo a adquirir uma grande popularidade e possui diversas aplicabilidades na ciência, nomeadamente na obtenção de imagens de amostras vivas e de informação computadorizada tridimensional na pesquisa biológica, na análise química e de materiais, principalmente na área de neuroanatomia e neurofisiologia.

Fonte: [Wikipedia](https://www.wikiwand.com/pt/Microscopia_confocal#:~:text=A%20Microscopia%20confocal%20%C3%A9%20uma,por%20Marvin%20Minsky%2C%20em%201955.)

Este repositório tem como intuito o desenvolvimento de um software que implementa a interface de configuração de um microscópio confocal. O modelo usado como base é o [LSM 900](https://www.zeiss.com/microscopy/int/products/confocal-microscopes/compact-confocal-lsm-900-with-airyscan2-for-multiplex-fluorescence-imaging.html) da empresa Zeiss

O programa microscopia_confocal.py recebe como parâmetros as seguintes variáveis:
- rótulo para a célula em estudo, na variável **tipo_celula**
- a resolução é escolhida em termos de pixels, variando de 32x1 até 6144x6144, através das variáveis **resolucaoX** e **resolucaoY**
- valor de ajuste de resolução da profundidade de imagem, através da variável **resolucaoZ**
- taxa de aquisição em frames por segundo **frame_taxa_aquisicao**
- valor contínuo de zoom entre 0.5x e 40x, na variável **zoom**
- valor de abertura confocal, na variável abertura
- valor em graus de 0 a 360 do angulo de rotação do scanner com passo de 0.1 grau, na variável **rotacao**
- modo de detecção, pelo modelo Zeiss LSM 900, pode ser confocal ou airyscan, na variável **modo_deteccao**
- comprimento de onda do laser utilizado, acessado por meio de índice em lista com valores fixos, na variável **ind_laser**, com acesso aos respectivos valores
    - 1 = 405nm
    - 2 = 488nm
    - 3 = 561nm
    - 4 = 640nm
