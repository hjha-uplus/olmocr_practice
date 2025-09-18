# olmOCR practice


## run
* initialize vllm server
```console
source .venv/bin/activate
vllm serve allenai/olmOCR-7B-0825-FP8 --served-model-name olmocr --max-model-len 16384
```
* run pipeline
```console
# Use external vLLM server instead of local one
python -m olmocr.pipeline ./localworkspace2 --server http://0.0.0.0:8000 --markdown --pdfs test/data/*.pdf
```

## Note
* prompt
```
from olmocr.prompts.prompts import build_finetuning_prompt, build_no_anchoring_yaml_prompt
```

## reference

* [olmOCR](https://github.com/allenai/olmocr)