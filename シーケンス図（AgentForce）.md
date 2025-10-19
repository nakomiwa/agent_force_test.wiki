```mermaid
sequenceDiagram
    participant Main as main_notebook
    participant CSP as CustomerSummarizePrompt
    participant OpenAI as OpenAI API
    participant MLflow as MLflow
    participant YAML as YAML Files
    
    Main->>CSP: evaluate()
    
    Note over CSP: 既存回答の取得
    CSP->>YAML: load_yaml("CustomerSummarizePrompt", "answer.yaml")
    YAML-->>CSP: existing_answer
    
    Note over CSP: 評価項目の取得
    CSP->>YAML: load_yaml("Common", "prompt.yaml")
    YAML-->>CSP: common_eval_items
    CSP->>YAML: load_yaml("CustomerSummarizePrompt", "prompt.yaml")
    YAML-->>CSP: class_eval_items
    
    Note over CSP: LLM評価の実行
    CSP->>OpenAI: chat.completions.create() [評価用プロンプト]
    OpenAI-->>CSP: evaluation_result
    
    Note over CSP: MLflowログ記録
    CSP->>CSP: _log_to_mlflow()
    CSP->>MLflow: _setup_mlflow_experiment()
    CSP->>MLflow: start_run()
    CSP->>MLflow: log_param()
    CSP->>MLflow: log_metric()
    CSP->>MLflow: log_text()
    
    CSP-->>Main: evaluation_data
```
