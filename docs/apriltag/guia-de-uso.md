# Guia de uso

Fluxo completo para gerar trajetórias 3D de AprilTags com o FreeMoCap adaptado. As etapas de gravação e calibração são as do FreeMoCap original; para detalhes delas veja a [documentação oficial](https://freemocap.github.io/documentation/).

1. [Preparar as tags](#1-preparar-as-tags)
2. [Preparar as câmeras](#2-preparar-as-câmeras)
3. [Calibrar as câmeras (ChArUco)](#3-calibrar-as-câmeras-charuco)
4. [Gravar](#4-gravar)
5. [Processar com o tracker AprilTag](#5-processar-com-o-tracker-apriltag)
6. [Visualizar e conferir](#6-visualizar-e-conferir)
7. [Arquivos de saída](#7-arquivos-de-saída)
8. [Analisar o erro de reprojeção](#8-analisar-o-erro-de-reprojeção)
9. [Uso sem a interface gráfica](#9-uso-sem-a-interface-gráfica)
10. [Usando a saída como groundtruth de VIO](#10-usando-a-saída-como-groundtruth-de-vio)

---

## 1. Preparar as tags

- **Família:** `tag36h11` (padrão). Gere as imagens no repositório oficial [AprilRobotics/apriltag-imgs](https://github.com/AprilRobotics/apriltag-imgs).
- **IDs:** por padrão o sistema rastreia as tags **0, 1, 2 e 3**. Outros IDs podem ser configurados na interface (seção 5). O visualizador 3D supõe IDs sequenciais começando em 0. Com outros IDs, os rótulos na tela podem sair trocados, mas os arquivos salvos ficam corretos.
- **Impressão:** imprima sem escalar, cole sobre superfície rígida e plana e mantenha a borda branca ao redor da tag. Meça o lado real impresso, útil para conferir a escala 3D depois.
- **Fixação:** prenda as tags rigidamente ao dispositivo cujo movimento você quer medir (no nosso caso, o sensor de VIO). Usar várias tags em faces diferentes aumenta a chance de pelo menos uma estar visível por pelo menos duas câmeras.

## 2. Preparar as câmeras

- Use pelo menos **duas** câmeras com visão sobreposta da área de movimento. Mais câmeras reduzem oclusões e a incerteza da triangulação.
- **Trave o foco.** Câmeras com autofoco mudam a geometria da lente durante a gravação e invalidam a calibração. No Linux dá para fazer isso com `v4l2-ctl`:

  ```bash
  v4l2-ctl --list-devices                                   # descobre o /dev/videoN de cada câmera
  v4l2-ctl -d /dev/video4 --set-ctrl=focus_automatic_continuous=0
  v4l2-ctl -d /dev/video4 --set-ctrl=focus_absolute=240     # valor encontrado deixando o autofoco convergir antes
  ```

  Faça isso **antes** de calibrar e não mexa mais no foco até o fim das gravações.
- Fixe as câmeras (tripés ou suportes). Se alguma câmera se mover, é preciso calibrar de novo.
- Prefira iluminação uniforme e exposição curta: borrão de movimento piora muito a detecção das tags.

## 3. Calibrar as câmeras (ChArUco)

Idêntico ao FreeMoCap original:

1. Na aba de câmeras, grave um vídeo de calibração movendo o tabuleiro ChArUco por todo o volume de captura, de forma que ele apareça em várias câmeras ao mesmo tempo.
2. No painel de calibração, escolha o tabuleiro em **Charuco Board** e informe o lado do quadrado **medido no papel impresso** em **Charuco square size (mm)**. Essa medida define a escala de toda a saída 3D, que sai **em milímetros**. No TCC usamos o tabuleiro 7x5 com quadrado de 41 mm.
3. Opcional: marque **Use initial Charuco board position as groundplane origin**. Assim a origem e os eixos do sistema de coordenadas 3D ficam presos ao tabuleiro na posição inicial da gravação de calibração, o que dá um referencial fixo e reprodutível para o groundtruth. Deixe o tabuleiro parado e totalmente visível no início da gravação. Se algum canto não for detectado nesse quadro, a calibração falha com uma mensagem explicando o motivo (validação adicionada neste fork).
4. Clique em **Run calibration...**. O resultado é um arquivo `*_camera_calibration.toml`.

## 4. Gravar

Grave normalmente pela aba de câmeras, com as tags se movendo no volume calibrado. Os vídeos sincronizados ficam em `<gravação>/synchronized_videos/`.

## 5. Processar com o tracker AprilTag

No painel de processamento, expanda **2d Image Trackers**:

| Parâmetro | Padrão | Descrição |
|---|---|---|
| **Selected Tracker** | `AprilTag` | Escolhe entre `AprilTag` e `Mediapipe` (o tracker original de corpo). Ao trocar, a interface mostra só os parâmetros do tracker escolhido. |
| **Tag IDs (space separated)** | `0 1 2 3` | IDs das tags a rastrear, separados por espaço. A ordem define a ordem dos pontos na saída. |
| **Point Mode** | `both` | `center`: 1 ponto por tag (centro). `corners`: 4 pontos (cantos). `both`: 5 pontos (centro + 4 cantos). |
| **Families** | `tag36h11` | Família de AprilTag passada ao detector `pupil-apriltags`. |
| **Number of Threads** | `1` | Threads do detector. **Mantenha em 1**: com mais de uma thread o processo pode terminar com *segmentation fault*. |
| **Quad Decimate** | `1.0` | Reduz a resolução da imagem antes de procurar os quadriláteros. Valores maiores aceleram, mas perdem tags pequenas ou distantes. |

As demais seções (**Anipose Triangulation**, **Reprojection Error Filtering**, **Butterworth Filter**) são do FreeMoCap original e valem para qualquer tracker. Nas gravações do TCC usamos triangulação simples (sem RANSAC), sem filtragem por erro de reprojeção e com Butterworth de 4ª ordem com corte em 7 Hz a 30 fps.

Clique no botão de processar. Ao iniciar, a pasta `annotated_videos` da gravação é **apagada e recriada**, para não misturar vídeos anotados de trackers diferentes.

## 6. Visualizar e conferir

- **Vídeos anotados** (`annotated_videos/*_apriltag.mp4`): cada tag detectada recebe um contorno verde, o centro em vermelho, o ID em azul e uma cruz ciano em cada ponto rastreado. É a forma mais rápida de conferir se a detecção 2D funcionou.
- **Aba Data Viewer**:
  - **Visualizador 3D:** as tags aparecem como quadrados (arestas ligando os 4 cantos).
  - **Elipsoides de incerteza** (em ciano): calculadas em segundo plano depois que os dados carregam, então aparecem alguns segundos depois. Cada elipsoide mostra a incerteza 1σ da posição 3D de um ponto, supondo erro de detecção de 3 px em cada câmera. Elas servem só para visualização e não são salvas em disco.
  - **Tabela de posições** (à direita): coordenadas X, Y, Z de cada ponto no quadro atual, **em metros**. A caixa *Show Centers Only* mostra só os centros das tags.

## 7. Arquivos de saída

Os nomes começam com `apriltag_`, o nome do modelo de tracking.

| Arquivo | Formato | Conteúdo |
|---|---|---|
| `output_data/raw_data/apriltag_2dData_numCams_numFrames_numTrackedPoints_pixelXY.npy` | `(câmeras, frames, pontos, 3)` | Detecções 2D em pixels. A 3ª coordenada é sempre 0. `NaN` onde a tag não foi detectada. |
| `output_data/raw_data/apriltag_3dData_numFrames_numTrackedPoints_spatialXYZ.npy` | `(frames, pontos, 3)` | Triangulação 3D **bruta**, em mm, antes de qualquer filtro |
| `output_data/raw_data/apriltag_3dData_numFrames_numTrackedPoints_reprojectionError.npy` | `(frames, pontos)` | Erro de reprojeção médio entre as câmeras, em pixels |
| `output_data/raw_data/apriltag_3dData_numCams_numFrames_numTrackedPoints_reprojectionError.npy` | `(câmeras, frames, pontos)` | Erro de reprojeção por câmera, em pixels |
| `output_data/apriltag_body_3d_xyz.npy` | `(frames, pontos, 3)` | Trajetória 3D **final** em mm, depois do preenchimento de lacunas e do filtro Butterworth (se ativado) |
| `output_data/apriltag_body_3d_xyz.csv` | 1 linha por frame | Mesmos dados do `.npy` acima, em colunas `<ponto>_x/_y/_z` |
| `output_data/recording_parameters.json` | JSON | Parâmetros usados no processamento, inclusive `tag_ids` e `point_mode` |
| `synchronized_videos/timestamps/Camera_XXX_synchronized_binary.npy` | `(frames,)` | Timestamp de cada frame, por câmera |

**Ordem dos pontos.** Para cada ID em *Tag IDs*, na ordem configurada, vêm os pontos da tag. Em modo `both`:

```
tag0_center, tag0_corner0, tag0_corner1, tag0_corner2, tag0_corner3,
tag1_center, tag1_corner0, ...
```

Com 4 tags em modo `both` são 20 pontos. A numeração dos cantos é a do `pupil-apriltags`. O FreeMoCap também gera arquivos de "centro de massa" e de "ossos rígidos", que não têm significado para tags e podem ser ignorados.

## 8. Analisar o erro de reprojeção

O script [`explorar_erro_reprojecao.py`](../../explorar_erro_reprojecao.py), na raiz do repositório, lê os arquivos de erro de reprojeção e mostra estatísticas por câmera, por ponto e por tag, com gráficos:

```bash
python explorar_erro_reprojecao.py --path <gravação>/output_data/raw_data
python explorar_erro_reprojecao.py --path <...>/raw_data --tag_ids 0 1 2 3 --point_mode both
python explorar_erro_reprojecao.py --path <...>/raw_data --no_plots     # só texto
```

## 9. Uso sem a interface gráfica

Pelo `skellytracker` modificado:

```bash
# Demo ao vivo com a webcam (tags 0–3)
skellytracker apriltag_tracker

# Só a detecção 2D, numa pasta de vídeos sincronizados (mesmo formato do FreeMoCap)
python -m skellytracker.scripts.run_apriltag_tracking_stack_test <gravação>/synchronized_videos \
    --tag-ids 0 1 2 3 --point-mode both
```

O segundo comando grava o `.npy` 2D em `<gravação>/output_data/raw_data/`. A triangulação continua sendo feita pelo FreeMoCap.

## 10. Usando a saída como groundtruth de VIO

Alguns cuidados que aprendemos no TCC:

- **Unidades e referencial.** As posições estão em **milímetros**, no referencial da calibração. Se você marcou *groundplane* na calibração, o referencial é o do tabuleiro ChArUco; se não, é o da câmera 0.
- **Tempo.** Os timestamps em `synchronized_videos/timestamps/` estão em **nanossegundos**, num relógio monotônico da máquina que gravou, e não em horário Unix. Para comparar com o VIO é preciso alinhar os dois relógios, por exemplo com um movimento brusco identificável nas duas fontes ou por correlação cruzada das velocidades.
- **Posição vs. orientação.** A ferramenta entrega **pontos** 3D (centro e cantos). Ela não estima a orientação da tag. A orientação pode ser calculada a partir dos 4 cantos de uma tag, ou ajustando um corpo rígido aos pontos de várias tags.
- **Lacunas e outliers.** Quadros em que a tag foi vista por menos de duas câmeras viram `NaN` no arquivo bruto. Lacunas curtas são preenchidas por interpolação no arquivo final. Erros grandes de detecção podem gerar pontos 3D absurdos. Antes de usar como referência, filtre pelo erro de reprojeção e confira a distância entre cantos da mesma tag: ela deve ficar constante e igual ao lado impresso.
- **Dados brutos vs. filtrados.** O filtro Butterworth suaviza a trajetória e atenua movimentos rápidos. Se for derivar velocidade ou aceleração, avalie se o arquivo bruto (`raw_data/..._spatialXYZ.npy`) com um filtro seu não é mais adequado.
