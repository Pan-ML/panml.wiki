## Installation
```bash
git clone https://github.com/wanoz/panml.git
```

## Usage
### Importing the module
```python
# Import panml
from panml.models import ModelPack

# Import other modules/packages as required
import numpy as np
import pandas as pd
import torch
import torch.nn as nn
import torch.nn.functional as F
...
```

### Using open source models from HuggingFace Hub
Create model pack to load model from HuggingFace Hub
```python
lm = ModelPack(model='gpt2', source='huggingface')
```

Generate output
```python
output = lm.predict('hello world is')
print(output['text'])
```
```
# Output
'hello world is a place where people can live and work together, and where people can live and work together, and where people can live and work together'
```

### Using models from OpenAI
Create model pack from OpenAI model description and API key
```python
lm = ModelPack(model='text-davinci-002', source='openai', api_key=<your_openai_key>)
```

Generate output
```python
output = lm.predict('What is the best way to live a healthy lifestyle?')
output['text']
```
```
# Output
\nThe best way to live a healthy lifestyle is to eat healthy foods, get regular exercise, 
and get enough sleep.
```