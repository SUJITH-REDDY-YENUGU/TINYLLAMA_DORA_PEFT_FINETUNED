# tinyllama-dora-model

## Model Description

This model is a parameter-efficient fine-tuned version of TinyLlama/TinyLlama-1.1B-Chat-v1.0 using DoRA combined with 4-bit quantization.

## Key Features

* Base Model: TinyLlama-1.1B-Chat
* Fine-tuning Method: DoRA
* Quantization: 4-bit
* Framework: Transformers and PEFT

## Intended Use

* Instruction-based text generation
* Conversational AI
* Research and experimentation

## Limitations

* Trained on a small dataset (1k samples)
* May produce incorrect or biased outputs
* Not suitable for production without further tuning

## Dataset

mlabonne/guanaco-llama2-1k

## Training Details

* Learning Rate: 5e-5
* Batch Size: 2
* Epochs: 1
* Optimizer: AdamW
* Mixed Precision: Enabled

## Results

* Validation Loss: 1.5644
* Perplexity = exp(loss)

## Installation

```bash
pip install transformers peft accelerate bitsandbytes
```

## Usage

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
from peft import PeftModel

base_model = "TinyLlama/TinyLlama-1.1B-Chat-v1.0"
adapter_model = "Sujith2121/tinyllama-dora-model"

tokenizer = AutoTokenizer.from_pretrained(adapter_model)

model = AutoModelForCausalLM.from_pretrained(base_model, device_map="auto")
model = PeftModel.from_pretrained(model, adapter_model)

prompt = "Explain Docker simply"

inputs = tokenizer(prompt, return_tensors="pt").to("cuda")
outputs = model.generate(**inputs, max_new_tokens=100)

print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

## Project Structure

* adapter_model.safetensors: Trained DoRA adapter weights
* adapter_config.json: PEFT configuration
* tokenizer files: Tokenizer configuration
* training_args.bin: Training arguments

## Future Improvements

* Train on larger dataset
* Add evaluation benchmarks (BLEU, ROUGE, etc.)
* Hyperparameter tuning
* Deploy as API

## License

Apache 2.0
