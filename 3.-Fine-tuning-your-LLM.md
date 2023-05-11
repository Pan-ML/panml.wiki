### Using open source models from HuggingFace Hub
Create model pack to load model from HuggingFace Hub
```python
lm = ModelPack(model='gpt2', source='huggingface')
```

Fine tune the model with your own data from Pandas dataframe - execute in self-supervised autoregressive training regime.
```python
# Specify train args
train_args = {
    'title': 'my_tuned_gpt2',
    'num_train_epochs' : 5,
    'mlm': False,
    'optimizer': 'adamw_torch',
    'per_device_train_batch_size': 10,
    'per_device_eval_batch_size': 10,
    'warmup_steps': 20,
    'weight_decay': 0.01,
    'logging_steps': 10,
    'output_dir': './results',
    'logging_dir': './logs',
    'save_model': True,
}

# Prepare data
x = df['some_text']
y = x

# Train model
lm.fit(x, y, train_args, instruct=False)
```

Generate output with the fine tuned model
```python
output = lm.predict('hello world is', display_probability=True)
print(output['text'])
```