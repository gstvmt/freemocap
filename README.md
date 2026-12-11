# FreeMoCap + AprilTag

> [!IMPORTANT]
> Este é um fork do [FreeMoCap](https://github.com/freemocap/freemocap) adaptado para fazer captura de movimento 3D de **marcadores AprilTag**, usado para gerar *groundtruth* de odometria visual-inercial (VIO). O README original do FreeMoCap está preservado, recolhido, no fim desta página.

## A adaptação

O FreeMoCap é um sistema de captura de movimento do **corpo humano** que funciona com câmeras comuns. O pipeline dele tem quatro etapas:

1. sincroniza as câmeras;
2. calibra as câmeras com um tabuleiro ChArUco;
3. detecta pontos do corpo em 2D em cada câmera, com o MediaPipe;
4. triangula esses pontos em 3D e filtra as trajetórias.

Só a terceira etapa é específica de corpo humano. Trocamos o detector de corpo por um **detector de AprilTags** e reaproveitamos o resto do pipeline. O resultado é a trajetória 3D, em milímetros, do centro e dos 4 cantos de cada tag.

Para isso, alteramos dois repositórios:

- **[`skellytracker`](https://github.com/gstvmt/skellytracker)** (biblioteca de detectores 2D do FreeMoCap): ganhou um novo tracker, o `AprilTagTracker`. Ele é baseado no [`pupil-apriltags`](https://github.com/pupil-labs/apriltags) e reserva uma posição fixa na saída para cada ponto de cada tag (`tag0_center`, `tag0_corner0`, …). Quando a tag não é detectada, essas posições ficam com `NaN`.
- **`freemocap`** (este repositório):
  - a interface ganhou um seletor de tracker (AprilTag ou MediaPipe) com os parâmetros das tags;
  - o pipeline deixou de exigir um esqueleto humano;
  - o visualizador 3D passou a desenhar as tags como quadrados;
  - a aba de visualização ganhou uma tabela com a posição de cada ponto e elipsoides de incerteza da triangulação.

No FreeMoCap original, o `skellytracker` é instalado como pacote do PyPI. Como precisamos da versão modificada, ele entra aqui como **submódulo git**, em `submodules/skellytracker`, e é instalado por cima da versão do PyPI. Por isso a instalação abaixo tem um passo a mais do que a do FreeMoCap.

| Repositório | Base (upstream) | Branch da adaptação |
|---|---|---|
| [`gstvmt/freemocap`](https://github.com/gstvmt/freemocap) | v1.7.4 | `feat/apriltag-test` |
| [`gstvmt/skellytracker`](https://github.com/gstvmt/skellytracker) | v2025.10.1024 | `feature/apriltag-integration` |

## Instalação

**Requisitos:** Linux (testado no Ubuntu), Python 3.10–3.12 (usamos 3.12), [conda](https://docs.conda.io/en/latest/miniconda.html), git e duas ou mais câmeras USB.

> [!IMPORTANT]
> A ordem dos passos importa. O passo 3 instala o `skellytracker` **original** do PyPI, que não tem o tracker de AprilTag, e o passo 4 o substitui pelo fork. Se você rodar o passo 3 de novo no futuro, repita o passo 4.

**1. Clonar junto com o submódulo**

```bash
git clone --recurse-submodules -b feat/apriltag-test https://github.com/gstvmt/freemocap.git
cd freemocap
```

Se você já clonou sem `--recurse-submodules`, rode `git submodule update --init`.

**2. Criar o ambiente**

```bash
conda create -n freemocap-env python=3.12 -y
conda activate freemocap-env
```

**3. Instalar o freemocap**

```bash
pip install -e .
```

**4. Substituir o skellytracker pelo fork com AprilTag**

```bash
pip install -e "./submodules/skellytracker[apriltag]"
```

O extra `[apriltag]` instala o detector `pupil-apriltags`. O fork tem o mesmo número de versão que o freemocap exige, então o pip aceita a troca sem conflito.

**5. Verificar**

```bash
pip show skellytracker | grep -i editable   # deve apontar para .../submodules/skellytracker
python -c "from skellytracker.trackers.apriltag_tracker import AprilTagTracker; print('ok')"
```

**6. Rodar**

```bash
freemocap
```

O tracker AprilTag já vem selecionado na aba de processamento. O passo a passo de uso (tags, câmeras, calibração, processamento e arquivos de saída) está no **[guia de uso](docs/apriltag/guia-de-uso.md)**.

### Problemas comuns

| Sintoma | Solução |
|---|---|
| `ModuleNotFoundError: skellytracker.trackers.apriltag_tracker` | O `skellytracker` do PyPI está ativo. Refaça o passo 4. |
| `AprilTagTracker requires pupil-apriltags` | Instale com o extra e com as aspas: `pip install -e "./submodules/skellytracker[apriltag]"` |
| *Segmentation fault* ao fim do processamento | Deixe **Number of Threads = 1** nos parâmetros do AprilTag (é o padrão). |
| Pasta `submodules/skellytracker` vazia | `git submodule update --init` |

## Créditos

Adaptação desenvolvida por Gustavo Mota Barros e Lucas Reis ([@LucasReis123](https://github.com/LucasReis123)) no Trabalho de Conclusão de Curso.
<!-- TODO: título do TCC, curso, instituição, orientador(a) e ano -->

O FreeMoCap e o SkellyTracker são da [FreeMoCap Foundation](https://freemocap.org), sob licença AGPLv3, mantida neste fork.

---

<details>
<summary><b>README original do FreeMoCap</b></summary>

<p align="center">
    <img src="https://github.com/freemocap/freemocap/assets/15314521/da1af7fe-f808-43dc-8f59-c579715d6593" height="240" alt="Project Logo">
</p> 


<h3 align="center">The FreeMoCap Project</h3>
<h4 align="center"> A free-and-open-source, hardware-and-software-agnostic, minimal-cost, research-grade, motion capture
system and platform for decentralized scientific research, education, and training</h2>


<p align="center">

<a href="https://doi.org/10.5281/zenodo.7233714">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.7233714.svg" alt=DOI-via-Zenodo.org>
  </a>

<a href="https://github.com/psf/black">
    <img alt="https://img.shields.io/badge/code%20style-black-000000.svg" src="https://img.shields.io/badge/code%20style-black-000000.svg">
  </a>

<a href="https://github.com/freemocap/freemocap/releases/latest">
        <img src="https://img.shields.io/github/release/freemocap/freemocap.svg" alt="Latest Release">
    </a>

<a href="https://github.com/freemocap/freemocap/blob/main/LICENSE">
        <img src="https://img.shields.io/badge/license-AGPL-blue.svg" alt="AGPLv3">
    </a>

<a href="https://github.com/freemocap/freemocap/issues">
        <img src="https://img.shields.io/badge/contributions-welcome-ff69b4.svg" alt="Contributions Welcome">
    </a>

<a href="https://github.com/psf/black">
    <img alt="https://img.shields.io/badge/code%20style-black-000000.svg" src="https://img.shields.io/badge/code%20style-black-000000.svg">
  </a>

<a href="https://discord.gg/SgdnzbHDTG">
    <img alt="Discord Community Server" src="https://dcbadge.vercel.app/api/server/SgdnzbHDTG?style=flat">
  </a>


</p>


https://user-images.githubusercontent.com/15314521/192062522-2a8d9305-f181-4869-a4b9-1aa068e094c9.mp4





--
## QUICKSTART

> [!NOTE] 
> For  detailed installation instructions, see our [official documentation's Installation page](https://freemocap.github.io/documentation/installation.html#detailed-pip-installation-instructions)


#### 0. Create a a Python 3.10 through 3.12 environment (python3.12 recommended)
#### 1. Install software via [pip](https://pypi.org/project/freemocap/#description):

```
pip install freemocap
```

#### 2. Launch the GUI by entering the command:

```
freemocap
``` 

####  3. A GUI should pop up that looks like this: 

   <img width="1457" alt="image" src="https://github.com/freemocap/freemocap/assets/15314521/90ef7e7b-48f3-4f46-8d4a-5b5bcc3254b3">

#### 4. Have fun! See the [Beginner Tutorials](https://freemocap.github.io/documentation/your-first-recording.html) on our official docs for detailed instructions.

#### 5. [Join the Discord and let us know how it went!](https://discord.gg/nxv5dNTfKT)



___
## Install/run from source code (i.e. the code in this repo)

Open an [Anaconda-enabled command prompt](https://www.anaconda.org) (or your preferred method of environment management) and enter the following commands:

1) Create a `Python` environment (Recommended version  is `python3.11`)

```bash
conda create -n freemocap-env python=3.11
```

2) Activate that newly created environment

```bash
conda activate freemocap-env
```

3) Clone the repository

```bash
git clone https://github.com/freemocap/freemocap
```

4) Navigate into the newly cloned/downloaded `freemocap` folder

```bash
cd freemocap
```

5) Install the package via the `pyproject.toml` file

```bash
pip install -e .
```

6) Launch the GUI (via the `freemocap.__main__.py` entry point)

```bash
python -m freemocap
```

A GUI should pop up!

___

## Documentation 

Our documentation is hosted at: https://freemocap.github.io/documentation

That site is built using `writerside` from this repository: https://github.com/freemocap/documentation

___



### Contribution Guidelines

Please read our contribution doc: [CONTRIBUTING.md](CONTRIBUTING.md)


## Related

[//]: # (* [project-name]&#40;#&#41; - Project description)

## Maintainers

* [Jon Matthis](https://github.com/jonmatthis)
* [Endurance Idehen](https://github.com/endurance)

## License

This project is licensed under the APGL License - see the [LICENSE](LICENSE) file for details.

If the AGPL does not work for your needs, we are happy to discuss terms to license this software to you with a different
agreement at a price point that increases exponentially as you
move [spiritually](https://www.gnu.org/philosophy/open-source-misses-the-point.en.html) away from the `AGPL`

</details>
