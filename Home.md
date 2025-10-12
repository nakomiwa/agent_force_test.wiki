classDiagram
    class BasePromptEvaluator {
        <<abstract>>
        +str YAML_FILENAME
        +str yaml_path
        +OpenAI client
        +dict config
        +str experiment_name
        
        +__init__(yaml_path, api_key)
        -_load_yaml() dict
        -_setup_mlflow_experiment()
        +generate_content(test_case, prompt_template, system_prompt)* str
        +evaluate_content(test_case, generated_content)* dict
        -_get_generation_config() dict
        -_get_evaluation_config() dict
        +run_evaluation()
        -_evaluate_single_version(version_name, prompt_config, test_cases)
        -_log_metrics(results)
        -_log_artifacts(version_name, prompt_template, system_prompt, results)
        -_generate_report(version_name, results) str
    }

    class CustomerSummaryEvaluator {
        +str YAML_FILENAME = "customer_summary_config.yaml"
        
        +__init__(yaml_path, api_key, experiment_name)
        -_get_generation_config() dict
        -_get_evaluation_config() dict
        +generate_content(test_case, prompt_template, system_prompt) str
        +evaluate_content(test_case, generated_content) dict
    }

    class SalesPersonaEvaluator {
        +str YAML_FILENAME = "sales_persona_config.yaml"
        
        +__init__(yaml_path, api_key, experiment_name)
        -_get_generation_config() dict
        -_get_evaluation_config() dict
        +generate_content(test_case, prompt_template, system_prompt) str
        +evaluate_content(test_case, generated_content) dict
    }

    class OpenAI {
        <<external>>
        +chat.completions.create()
    }

    class MLflow {
        <<external>>
        +create_experiment()
        +set_experiment()
        +start_run()
        +log_params()
        +log_metrics()
        +log_artifact()
    }

    class YAMLConfig {
        <<data>>
        +dict prompts
        +dict system_prompts
        +dict evaluation
        +dict test_data
    }

    BasePromptEvaluator <|-- CustomerSummaryEvaluator : 継承
    BasePromptEvaluator <|-- SalesPersonaEvaluator : 継承
    BasePromptEvaluator ..> OpenAI : 使用
    BasePromptEvaluator ..> MLflow : 使用
    BasePromptEvaluator o-- YAMLConfig : 保持
    CustomerSummaryEvaluator ..> YAMLConfig : customer_summary_config.yaml
    SalesPersonaEvaluator ..> YAMLConfig : sales_persona_config.yaml

    note for BasePromptEvaluator "テンプレートメソッドパターン\n- 共通ロジック: run_evaluation()\n- 抽象メソッド: generate_content(), evaluate_content()\n- LLMクライアント: 基底クラスで実装"
    
    note for CustomerSummaryEvaluator "顧客情報要約の評価\n- Temperature: 0.7 (生成)\n- Temperature: 0.1 (評価)\n- スコア計算: (conciseness + clarity + actionability) / 30"
    
    note for SalesPersonaEvaluator "営業人格模倣の評価\n- Temperature: 0.9 (生成)\n- Temperature: 0.1 (評価)\n- スコア計算: (persona_consistency + tone_appropriateness + response_quality) / 30"
