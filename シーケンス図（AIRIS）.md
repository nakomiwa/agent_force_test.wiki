```mermaid
sequenceDiagram
    participant Main as main_notebook
    participant CSP as CustomerSummarizePrompt
    participant Base as BacePrompt
    participant OpenAI as OpenAI API
    participant MLflow as MLflow
    participant YAML as YAML Files
    participant CSV as CSV Files
    
    Main->>CSP: run()
    CSP->>Base: run() [継承]
    
    Note over Base: 生成フェーズ
    Base->>CSP: generate()
    CSP->>CSV: load_customer_data()
    CSV-->>CSP: customer_data: str
    CSP->>YAML: load_yaml("CustomerSummarizePrompt", "prompt.yaml")
    YAML-->>CSP: prompt_template
    CSP->>OpenAI: chat.completions.create()
    OpenAI-->>CSP: generated_answer
    CSP->>YAML: save_yaml(answer_data, "answer.yaml")
    CSP-->>Base: answer: str
    
    Note over Base: 評価フェーズ
    Base->>CSP: evaluate(answer)
    CSP->>YAML: load_yaml("Common", "prompt.yaml")
    YAML-->>CSP: common_eval_items
    CSP->>YAML: load_yaml("CustomerSummarizePrompt", "prompt.yaml")
    YAML-->>CSP: class_eval_items
    CSP->>OpenAI: chat.completions.create() [評価用]
    OpenAI-->>CSP: evaluation_result
    CSP->>CSP: _log_to_mlflow()
    CSP->>MLflow: _setup_mlflow_experiment()
    CSP->>MLflow: start_run()
    CSP->>MLflow: log_param()
    CSP->>MLflow: log_metric()
    CSP->>MLflow: log_text()
    CSP-->>Base: evaluation_data
    
    Base-->>Main: {answer, evaluation}
```