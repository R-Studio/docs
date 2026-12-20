# Train AI Model

To train a model like Code Llama using a CSV dataset with PromQL queries, follow these steps:

### Steps to Train Code Llama with CSV Dataset

1. **Prepare Your Dataset**:
    * Ensure your CSV is well-structured, with each row representing a query.
    * Clean the data to remove any errors or irrelevant information.

2. **Convert CSV to JSON**:
    * Most training frameworks prefer JSON format. Use a script (e.g., in Python) to convert your CSV to JSON.
    * Example Python code:
        ```python
        import pandas as pd

        df = pd.read_csv('yourfile.csv')
        df.to_json('yourfile.json', orient='records', lines=True)
        ```

3. **Set Up Your Training Environment**:
    * Use platforms like Hugging Face or PyTorch.
    * Install necessary libraries:
        ```bash
        pip install transformers torch pandas
        ```

4. **Load Your Dataset**:
    * Load the JSON dataset in your training script.
    * Example:
        ```python
        from datasets import load_dataset

        dataset = load_dataset('json', data_files='yourfile.json')
        ```

5. **Fine-tune Code Llama**:
    * Use the Hugging Face Transformers library to fine-tune the model.
    * Example code snippet:
        ```python
        from transformers import AutoModelForCausalLM, Trainer, TrainingArguments

        model = AutoModelForCausalLM.from_pretrained('path/to/code-lama')
        training_args = TrainingArguments(
            output_dir='./results',
            num_train_epochs=3,
            per_device_train_batch_size=4,
            save_steps=10_000,
            save_total_limit=2,
        )

        trainer = Trainer(
            model=model,
            args=training_args,
            train_dataset=dataset['train'],
        )

        trainer.train()
        ```

6. **Evaluate and Save the Model**:
    * After training, evaluate the model's performance and save it for later use.
    * Example:
        ```python
        model.save_pretrained('path/to/save/model')
        ```

### Additional Tips
* **Hyperparameter Tuning**: Experiment with different parameters for better performance.
* **Data Augmentation**: If your dataset is small, consider augmenting it to improve model generalization.
* **Documentation**: Refer to the specific documentation for Code Llama and the libraries you're using for detailed instructions.

By following these steps, you can effectively train a model like Code Llama using your PromQL dataset.




Test if GPU is available in container:

docker run --rm --gpus all nvidia/cuda:12.1.0-base-ubuntu22.04 nvidia-smi