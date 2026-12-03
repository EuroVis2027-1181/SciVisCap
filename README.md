# SciVisCap: A Dataset and Benchmark for Captioning Scientific Visualization Images

SciVisCap is a dataset and benchmark for **scientific visualization (SciVis)
captioning**.

The dataset contains **3,642 SciVis figures from 1,013 IEEE Vis and SciVis
papers**, drawn from the VIS30K corpus and paired with their published captions
and figure-referencing paragraphs.



---

## Dataset

- **Hugging Face:** [https://huggingface.co/datasets/EuroVis2027-1181/SciVisCap](https://huggingface.co/datasets/EuroVis2027-1181/SciVisCap)
- **License:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (see [License](#license))

### Download

```bash
pip install huggingface_hub
huggingface-cli download EuroVis2027-1181/SciVisCap --repo-type dataset --local-dir ./data
```

```python
from datasets import load_dataset

ds = load_dataset("EuroVis2027-1181/SciVisCap")
```

### Splits

Splits are made at the **paper level** (by DOI, 80/10/10).

| split | figures | papers |
| --- | --- | --- |
| train | 2,887 | 815 |
| validation | 368 | 99 |
| test | 387 | 99 |
| **total** | **3,642** | **1,013** |


### Data fields

Each item is one figure from one paper: the rendering image, its published caption, the paragraph(s) that reference it, and paper/VIS30K metadata.

| field | type | description |
| --- | --- | --- |
| `id` | int | unique item id |
| `image` | image | the SciVis rendering |
| `caption` | string | published caption, recovered from the VIS30K caption crop via OCR |
| `referencing_paragraphs` | list[string] | paragraph(s) from the paper body that reference this figure |
| `figure_number` | string | figure number in the source paper (null for 39 figures) |
| `title`, `doi`, `paper_url` | string | source-paper metadata |
| `year` | int | publication year (1996–2020) |
| `conference` | string | `Vis` or `SciVis` |
| `vis_type` | int | VIS30K figure-type code: `15` = SciVis, `100` = unclassified in VIS30K |
| `vis_url` | string | original VIS30K URL for this figure |
| `cap_url` | string | original VIS30K caption-crop URL |

Captions and paragraphs were OCR-corrected against each paper's PDF text layer (spacing, line-break hyphens, misread characters); see the dataset card on Hugging Face for details and known limitations.

---

## Fine-tuned models

Open-weight MLLMs fine-tuned (LoRA) on the SciVisCap training split.

| model | base model | Hugging Face |
| --- | --- | --- |
| InternVL3.5-14B-SciVisCap | InternVL3.5-14B | [EuroVis2027-1181/InternVL-3.5-14B-SciVisCap](https://huggingface.co/EuroVis2027-1181/InternVL-3.5-14B-SciVisCap) |
| Llama-3.2-11B-Vision-SciVisCap | Llama-3.2-11B-Vision-Instruct | [EuroVis2027-1181/Llama-3.2-11B-Vision-SciVisCap](https://huggingface.co/EuroVis2027-1181/Llama-3.2-11B-Vision-SciVisCap) |
| Qwen3.8-27B-SciVisCap | Qwen3.8-27B | [EuroVis2027-1181/Qwen-3.8-27B-SciVisCap](https://huggingface.co/EuroVis2027-1181/Qwen-3.8-27B-SciVisCap) |
| LLaVA-OneVision-2-8B-SciVisCap | LLaVA-OneVision-2-8B-Instruct | [EuroVis2027-1181/LLaVA-OneVision-2-8B-SciVisCap](https://huggingface.co/EuroVis2027-1181/LLaVA-OneVision-2-8B-SciVisCap) |

### Download

```bash
huggingface-cli download EuroVis2027-1181/InternVL-3.5-14B-SciVisCap --local-dir ./models/internvl3.5-14b-scivis
huggingface-cli download EuroVis2027-1181/Llama-3.2-11B-Vision-SciVisCap --local-dir ./models/llama3.2-11b-vision-scivis
huggingface-cli download EuroVis2027-1181/Qwen-3.8-27B-SciVisCap --local-dir ./models/qwen3.8-27b-scivis
huggingface-cli download EuroVis2027-1181/LLaVA-OneVision-2-8B-SciVisCap --local-dir ./models/llava-onevision-2-8b-scivis
```

## License

**Dataset.** The SciVisCap annotations, extracted figure-referencing
paragraphs, captions, metadata, and splits are released under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Figure images and published captions remain © their original authors / IEEE
and are redistributed for non-commercial research use only. SciVisCap is
derived from [VIS30K](https://doi.org/10.1109/TVCG.2021.3054916); use of the
figures is also subject to VIS30K's terms.
