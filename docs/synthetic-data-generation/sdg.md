# 合成数据生成

## 1 任务分类

本项目提供了多种用于数据合成的 prompt，主要分布在以下目录：
- `nemo_skills/prompt/config/generic/` - 通用数据合成 prompt
- `nemo_skills/prompt/config/lean4/` - Lean4 形式化证明相关 prompt
- `recipes/*/prompts/` - 各 recipes 目录下的 prompt

### 1.1 Generic 目录 Prompt (`nemo_skills/prompt/config/generic/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `default.yaml` | **默认 Prompt**：不包含额外指令的默认 prompt，可用于指令遵循评测 (如 ifeval) |
| `math.yaml` | **数学评测 Prompt**：用于数学基准评测 (如 gsm8k, math)，要求将答案放在 `\boxed{}` 中 |
| `math-base.yaml` | **基础数学 Prompt**：基础数学评测 prompt，要求逐步推理并将答案放在 `\boxed{}` 中 |
| `general-boxed.yaml` | **通用 boxed Prompt**：用于所有使用 boxed 格式的基准评测 (如 math, mmlu-pro, gpqa) |
| `matharena.yaml` | **MathArena Prompt**：用于 MathArena 数学竞技场评测 |
| `physics.yaml` | **物理评测 Prompt**：用于物理开放性问题，要求使用 LaTeX 格式，将答案放在 `\boxed{}` 中 |
| `ugphysics.yaml` | **本科物理 Prompt**：用于本科级别物理问题的评测 (UGPhysics) |
| `codegen.yaml` | **代码生成 Prompt (通用/用户版)**：用于 Python 代码补全的评测 prompt (指令通常放在 User 角色中) |
| `codegen_system.yaml` | **代码生成 Prompt (系统版)**：针对支持 System Prompt 的模型，将核心指令放在 System 角色中 |
| `fim.yaml` | **Fill-in-the-Middle Prompt**：用于代码中间缺失部分补全的评测 |
| `dsbench-da.yaml` | **DSBench 数据分析 (工具模式)**：DSBench 数据分析基准评测，使用 Python 工具读取 Excel 文件 |
| `dsbench-da-incontext.yaml` | **DSBench 数据分析 (上下文模式)**：DSBench 数据分析基准评测，将 Excel 内容嵌入 prompt |
| `text_to_sql.yaml` | **Text-to-SQL Prompt**：用于文本到 SQL 查询转换的评测 |
| `hle.yaml` | **HLE Prompt**：用于 Humanity's Last Exam (HLE) 评测任务，侧重于高难度逻辑与跨学科常识 |
| `problem-augmentation.yaml` | **问题增强**：根据给定的问题生成相似的数学问题，要求新问题合理且可解 |
| `problem-augmentation-similar.yaml` | **深度问题增强**：生成受原问题启发的问题，但需要使用不同的解题方法，不仅仅改变数字和上下文 |
| `gensynthesis.yaml` | **解综合**：将多个候选解综合成一个更好的新解，提取各候选解的最佳元素 |
| `genselect.yaml` | **解选择**：分析多个候选解，从数学角度识别最佳解 |

### 1.2 Lean4 形式化证明 Prompt

| Prompt 文件 | 功能描述 |
|------------|---------|
| `backtranslation.yaml` | **反向翻译**：将 Lean4 代码翻译为自然语言 |
| `nat-to-lean4.yaml` | **自然语言形式化**：将自然语言描述转换为 Lean4 形式化证明 |
| `autoformalization.yaml` | **自动形式化**：将非形式化数学推理自动形式化为 Lean4 证明 |
| `formal-proof.yaml` | **形式证明生成**：生成 Lean4 形式化证明 |
| `goedel-prover-v2.yaml` | **Goedel Prover v2**：使用 Goedel Prover v2 进行形式化证明 |
| `refinement_*.yaml` | **证明精化**：根据不同错误类型（代码错误、解析错误、一致性错误）精化形式化证明 |

### 1.3 OpenMathReasoning Prompts (`recipes/openmathreasoning/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `extract-problems.yaml` | **问题提取**：从数学论坛帖子中提取一个或多个数学问题，并将其重新表述为清晰简洁的问题陈述 |
| `extract-answers.yaml` | **答案提取**：从论坛讨论中提取问题的答案（数值或数学表达式） |
| `classify-if-proof.yaml` | **证明题分类**：判断问题是否为证明题（包含 "prove that", "show that" 等） |
| `classify-if-binary.yaml` | **二元分类**：对问题进行二元分类 |
| `classify-if-mcq.yaml` | **选择题分类**：判断问题是否为选择题 |
| `classify-if-invalid.yaml` | **无效问题分类**：识别并过滤无效问题 |
| `classify-tir-novelty.yaml` | **TIR 新颖性分类**：评估 Thought-Inner-Region (TIR) 的新颖性 |
| `classify-tir-significance.yaml` | **TIR 重要性分类**：评估 TIR 的重要性程度 |
| `convert-proofs.yaml` | **证明转换**：将证明转换为指定格式 |
| `math-tir-detailed.yaml` | **TIR 详细推理**：使用 Python 代码进行数学推理和计算，要求将最终答案放在 `\boxed{}` 中 |
| `summarize-solution.yaml` | **解题总结**：将冗长的解题过程清理为简洁正确的最终解答 |
| `summarize-genselect.yaml` | **GenSelect 总结**：将评判多个解的冗长反馈清理为简洁的最终判断 |

### 1.4 OpenCodeReasoning Prompts (`recipes/opencodereasoning/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `generate_python_soln.yaml` | **Python 解生成**：使用 Python 语言逐步解决编程问题，最终以 ```python 格式输出代码 |
| `generate_cpp_soln.yaml` | **C++ 解生成**：使用 C++ 语言逐步解决编程问题，最终以 ```cpp 格式输出代码 |

### 1.5 OpenScienceReasoning Prompts (`recipes/opensciencereasoning/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `mcq_four_options.yaml` | **四选项选择题生成**：根据指定主题和子主题生成四个选项的选择题，支持不同难度级别 |
| `mcq_ten_options.yaml` | **十选项选择题生成**：根据指定主题和子主题生成十个选项的选择题 |
| `mcq_augment_similar.yaml` | **选择题相似增强**：根据给定的选择题生成相似的问题（仅改变数字和上下文） |
| `mcq_augment_inspired_by.yaml` | **选择题启发增强**：根据给定的选择题生成受启发的问题，需要不同的解题方法 |
| `subtopic_expansion.yaml` | **子主题扩展**：根据给定的主题生成高级子主题列表，用于构建挑战性问题 |

### 1.6 OpenReasoning Prompts (`recipes/openreasoning/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `science_question_generation_prompt.yaml` | **科学问题生成**：根据指定主题、子主题和难度级别生成科学问题 |
| `science_question_augmentation_prompt.yaml` | **科学问题增强**：生成受原问题启发的科学问题，要求使用不同的解题方法 |

### 1.7 NOC Reasoning Agent Prompts (`recipes/noc-reasoning-agent/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `prompt_incident.yaml` | **事件处理 Prompt**：NOC 工程师解决网络事件的系统 prompt，包含完整的工具定义和事件处理流程 |
| `prompt_reasoning.yaml` | **推理过程 Prompt**：生成详细的推理过程解释，使用第一人称描述故障排查步骤和决策依据 |
| `shortened_prompt_reasoning.yaml` | **简化推理 Prompt**：简化版的推理过程 prompt，生成更简洁的技术推理 |
| `formatting_prompt.yaml` | **格式化 Prompt**：将事件日志和 SOP 转换为标准化的 JSON playbook 格式 |

### 1.8 LibTrace Prompts (`recipes/libtrace/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `applicability-relevance.yaml` | **适用性评估**：评估代码/函数/类型对特定领域问题的适用性和相关性 |
| `problem-generation.yaml` | **问题生成**：基于给定的代码/函数生成需要使用该代码解决的现实领域问题 |

### 1.9 Proof-Gen-Verification Prompts (`recipes/proof-gen-verification/prompts/`)

| Prompt 文件 | 功能描述 |
|------------|---------|
| `prover.yaml` | **证明生成**：生成数学问题的完整证明，要求步骤详细、解释清晰，最终答案放在 `\boxed{}` 中 |
| `prover_final_ans.yaml` | **证明生成（无答案框）**：生成数学问题的完整证明，不要求 `\boxed{}` 格式 |

## 2 使用

本节以 `codegen.yaml` 为例，介绍如何使用 prompt 生成数据。

### 2.1 基本流程

使用 prompt 生成数据的基本流程如下：

1. **加载 Prompt 配置**：使用 `get_prompt()` 函数加载 YAML 配置文件
2. **准备输入数据**：将待处理的数据组织成字典格式
3. **构建 Prompt**：使用 `prompt.fill()` 方法填充 prompt 模板
4. **调用模型推理**：将填充后的 prompt 发送给模型获取响应
5. **后处理**：解析模型输出，提取需要的结果

### 2.2 代码示例

```python
from nemo_skills.prompt.utils import get_prompt
from transformers import AutoTokenizer

# 1. 加载 tokenizer（用于格式化 prompt）
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-7B-Instruct")

# 2. 加载 prompt 配置
prompt = get_prompt(
    prompt_config="generic/codegen",  # 对应 nemo_skills/prompt/config/generic/codegen.yaml
    tokenizer=tokenizer
)

# 3. 准备输入数据
input_dict = {
    "question": "Write a function to calculate the factorial of a number."
}

# 4. 构建填充后的 prompt（返回消息列表）
messages = prompt.fill(input_dict)
# 输出: [{"role": "user", "content": "Here is a problem for which you need to generate/complete code:\nWrite a function to calculate the factorial of a number.\n\nPlease continue to complete the function with python programming language. You are not allowed to modify the given code and do the completion only.\n\nThe solution should be in the following format:\n```python\n# Your code here\n```"}]

# 或者格式化为字符串
prompt_string = prompt.fill(input_dict, format_as_string=True)
```

### 2.3 动态参数

prompt 中的 `{variable}` 占位符会在 `fill()` 时被替换：

```python
# codegen.yaml 中的 user 字段
user: |-
  Here is a problem for which you need to generate/complete code:
  {question}
  ...

# fill 时传入不同的 question
input_dict = {"question": "Write a function to reverse a string."}
prompt.fill(input_dict)
```

### 2.4 高级用法

#### 2.4.1 使用 Few-Shot Examples

```python
# 加载带有 few-shot 示例的 prompt
prompt = get_prompt(
    prompt_config="generic/math",
    tokenizer=tokenizer,
    examples_type="gsm8k"  # 指定示例类型
)
```

#### 2.4.2 自定义 System Message

```python
prompt = get_prompt(
    prompt_config="generic/codegen",
    tokenizer=tokenizer,
    system_message="You are a Python expert. Write clean and efficient code."
)
```

#### 2.4.3 指定 Code Tags

```python
prompt = get_prompt(
    prompt_config="generic/codegen",
    tokenizer=tokenizer,
    code_tags="openmath"  # 指定代码标签格式
)
```

### 2.5 在推理 pipeline 中使用

项目提供了完整的推理 pipeline，可以在配置中直接指定 prompt：

```yaml
# inference.yaml
prompt_config: generic/codegen
inference:
  model: Qwen/Qwen2.5-7B-Instruct
  server_type: vllm
```

然后运行：

```bash
ns --config-file inference.yaml generate --input-file problems.jsonl --output-file solutions.jsonl
```

### 2.6 数据合成典型场景

| 场景 | 使用的 Prompt | 输入 | 输出 |
|------|--------------|------|------|
| 代码生成 | `codegen.yaml` | 代码补全题目 | 补全的代码 |
| 数学问题生成 | `problem-augmentation.yaml` | 原始数学问题 | 相似的新问题 |
| 解选择 | `genselect.yaml` | 问题 + 多个候选解 | 最佳解的索引 |
| 解综合 | `gensynthesis.yaml` | 问题 + 多个候选解 | 综合后的解 |
| 证明生成 | `prover.yaml` | 数学问题 | 详细证明步骤 |

## 3 生成数据验证

生成数据后，需要对数据进行验证和过滤以确保质量。本节介绍常用的验证方法和工具。

### 3.1 数据过滤器 (Filters)

项目在 `nemo_skills/training/data_preparation_utils/filters.py` 中提供了多种数据过滤器：

| 过滤器类 | 功能描述 |
|---------|---------|
| `DropIfRegexMatch` | 如果文本匹配正则表达式，则丢弃该数据 |
| `DropIfRegexNotMatch` | 如果文本不匹配正则表达式，则丢弃该数据 |
| `DropIfEqual` | 如果指定字段相等，则丢弃该数据 |
| `DropMultiBoxed` | 丢弃包含多个 `\boxed{}` 答案的数据（保留只有一个答案的） |
| `DropIncorrectCodeBlocks` | 丢弃代码块格式不正确的数据 |
| `DropIncorrectArithmetic` | 丢弃算术结果不正确的数据 |
| `MajorityFilter` | 保留多数投票一致的答案 |
| `RemoveContaminated` | 移除与基准测试污染的数据 |
| `RemoveLenOutliers` | 移除长度异常值 |
| `TrimPrefix` | 去除指定的前缀 |
| `TrimSolutions` | 修剪解答到指定格式 |
| `CodeTextFilter` | 过滤代码与文本比例异常的数据 |

### 3.2 使用示例

```python
from nemo_skills.training.data_preparation_utils.filters import (
    DropIfRegexMatch,
    DropMultiBoxed,
    RemoveContaminated,
)

# 丢弃包含特定关键词的数据
filter1 = DropIfRegexMatch(
    regex_patterns=["sorry", "cannot", "apologize"],
    text_key="solution"
)

# 丢弃多个答案的数据
filter2 = DropMultiBoxed(
    answer_key="answer"
)

# 去除污染数据
filter3 = RemoveContaminated(
    contamination_file="benchmark_problems.jsonl",
    problem_key="problem"
)
```

### 3.3 污染检测 (Contamination Detection)

项目提供了 `check_contamination.py` 用于检测合成数据是否与基准测试数据污染：

```bash
# 使用 LLM 检测污染
python -m nemo_skills.inference.check_contamination \
    --config-path . \
    --config-name check_contamination_config \
    input_file=synthetic_data.jsonl \
    output_file=contamination_results.jsonl
```

配置参数：

| 参数 | 说明 |
|-----|------|
| `retrieve_key` | 用于检索相似问题的字段名（默认: `problem`） |
| `top_k` | 检索的相似问题数量 |
| `check_both_ways` | 是否双向检查（问题A与B相似 + 问题B与A相似） |

### 3.4 格式验证

合成数据常见的格式验证：

```python
import re

def validate_solution(solution: str) -> bool:
    """验证解答格式"""
    # 检查是否包含 boxed 答案
    if '\\boxed{' not in solution:
        return False

    # 检查 boxed 格式
    boxed_pattern = r'\\boxed\{([^}]*)\}'
    matches = re.findall(boxed_pattern, solution)
    if len(matches) != 1:  # 应该只有一个答案
        return False

    return True

def validate_code(code: str) -> bool:
    """验证代码格式"""
    # 检查是否以代码块开始
    if not code.strip().startswith('```'):
        return False

    # 检查是否以代码块结束
    if not code.strip().endswith('```'):
        return False

    return True
```

### 3.5 质量评估指标

| 指标 | 说明 |
|-----|------|
| 答案正确率 | 模型输出答案与标准答案匹配的比例 |
| 格式合规率 | 输出符合指定格式（如 `\boxed{}`）的比例 |
| 多数投票一致率 | 多个采样中答案一致的比例 |
| 污染率 | 与基准测试数据相似的比例 |
| 长度分布 | 解答长度的均值、中位数、异常值比例 |

### 3.6 验证 Pipeline

典型的数据验证流程：

```python
# 1. 格式验证
valid_data = []
for item in generated_data:
    if validate_solution(item['solution']):
        valid_data.append(item)

# 2. 答案提取与验证
for item in valid_data:
    answer = extract_answer(item['solution'])
    item['extracted_answer'] = answer

# 3. 多数投票
answers = [item['extracted_answer'] for item in valid_data]
majority_answer = Counter(answers).most_common(1)[0][0]

# 4. 污染检测
filtered_data = []
for item in valid_data:
    if not is_contaminated(item, benchmark_data):
        filtered_data.append(item)

# 5. 保存验证后的数据
with open('validated_data.jsonl', 'w') as f:
    for item in filtered_data:
        f.write(json.dumps(item) + '\n')
```

## 4 特性、性能与易用性优化

### 4.1 系统优化

#### 4.1.1 异步生成 (Async Generation)

项目使用 `asyncio` 异步循环处理请求，支持高并发生成：

```python
# 配置最大并发数（默认 512）
max_concurrent_requests: int = 512

# 异步循环会自动维护并发请求
asyncio.run(self.async_loop(data))
```

- 使用 `Semaphore` 信号量控制并发数量
- 支持线程安全的输出写入（`asyncio.Lock`）
- 异步模式自动恢复原始顺序

#### 4.1.2 批处理与分块

- **批处理**：支持 `batch_size` 参数控制批量大小
- **分块处理**：`num_chunks` 参数将数据集分块，支持分布式生成

```python
num_chunks: int | None = None  # 指定分块数量
```

#### 4.1.3 断点续传

通过 `skip_filled` 参数启用断点续传，任务中断后可继续生成剩余样本：

```python
skip_filled: bool = False  # 跳过已生成的样本
```

**判断样本是否已完成的机制**：

使用 `_async_position`（异步位置索引）识别已完成样本。每个样本在进入生成流程时会被分配一个原始数据集中的索引：

```python
# 异步循环开始前，为每个样本分配位置索引
for idx, dp in enumerate(data):
    dp["_async_position"] = idx  # 记录原始索引 0, 1, 2, ...
```

**断点续传流程**：

1. **检查已完成样本**：读取 `-async` 临时文件，提取已完成样本的 `_async_position`

```python
def skip_completed_samples(self, data):
    filled_positions = set()

    # 读取临时文件，提取已完成的 position
    with open(self.cfg.output_file + "-async", "rt") as fin:
        for line in fin:
            pos = int(json.loads(line)[self.cfg.async_position_key])
            filled_positions.add(pos)
```

2. **过滤已完成样本**：遍历原始数据，只保留未完成的样本

```python
    remaining_data = []
    for idx, dp in enumerate(data):
        if idx in filled_positions:  # 已完成则跳过
            continue
        dp["_async_position"] = idx  # 剩余样本分配位置
        remaining_data.append(dp)
```

3. **增量生成**：只对剩余样本执行生成，结果追加到临时文件

**完整示例**：

假设原始数据有 5 条，生成到第 3 条时中断：

```
原始数据:   [0, 1, 2, 3, 4]  (索引 0-4)
已完成:     [0, 1, 2]        (写入临时文件，position=0,1,2)
待生成:     [3, 4]            (重新运行后过滤掉已完成的)
```

中断后重新运行：
1. 读取 `output_file-async`，得到 `filled_positions = {0, 1, 2}`
2. 遍历原始数据，索引 0,1,2 跳过
3. 只生成索引 3, 4 的样本
4. 结果追加到临时文件

**临时文件格式**：

每行是一条 JSON，包含生成结果和位置信息：

```json
{"generation": "...", "_async_position": 0}
{"generation": "...", "_async_position": 1}
{"generation": "...", "_async_position": 2}
```

#### 4.1.4 异步顺序恢复

异步模式下，任务按任意顺序完成，但输出保持原始顺序：

1. **记录位置**：每个数据点填充时添加 `_async_position` 键，记录原始索引

```python
for idx, dp in enumerate(data):
    dp["_async_position"] = idx  # 记录原始索引
```

2. **写入临时文件**：生成结果先写入 `-async` 临时文件，保留位置信息

3. **恢复顺序**：完成后读取临时文件，按 `_async_position` 排序后写入最终文件

```python
def restore_async_order(self):
    # 读取所有生成结果
    with open(self.cfg.output_file + "-async") as fin:
        generations = [json.loads(line) for line in fin]

    # 按原始索引排序
    ordered_generations = [None] * len(generations)
    for gen_dict in generations:
        async_pos = gen_dict.pop(self.cfg.async_position_key)
        ordered_generations[async_pos] = gen_dict

    # 写入最终文件（已按原始顺序）
    with open(self.cfg.output_file, "wt") as fout:
        for gen_dict in ordered_generations:
            fout.write(json.dumps(gen_dict) + "\n")

    # 删除临时文件
    Path(self.cfg.output_file + "-async").unlink()
```

#### 4.1.5 字段剔除与存储优化

在处理多模态数据（如带有 base64 图像或音频的问题）时，生成结果文件往往会变得巨大。SDG 提供了一个字段剔除机制：

- **功能**：在保存最终 JSONL 时自动剔除输入中的大字段（如 `image` 或 `audio` 数据），只保留文本部分和生成的答案。
- **配置**：通过 `drop_content_types` 参数指定需要剔除的内容类型。

#### 4.1.6 交替式评测 (Interleaved Evaluation)

在生成过程中，SDG 能够“边生成边评测”，实时反馈合成数据的质量：

- **特性**：如果配置了 `should_run_evaluation`，系统会在单个数据点生成并后处理完成后，立即调用 `evaluate_single_datapoint` 进行评测。
- **优势**：无需等待数万条数据全部生成完毕，即可从 `output_file-async` 临时文件中查看实时计算出的准确率或其他评估指标。

### 4.2 性能优化

#### 4.2.1 Parallel Thinking

支持并行思考模式，可同时生成多个候选解：

```python
from nemo_skills.inference.model.parallel_thinking import ParallelThinkingConfig

parallel_thinking = ParallelThinkingConfig(
    mode="genselect",  # 或者 "gensynthesis"
    window_size=5,  # 并行窗口大小
    solution_key="generation",
    filter_incomplete_solutions=True,
)
```

#### 4.2.2 Tool Calling 优化

- 支持动态设置代码执行次数
- 可配置随机范围 `(min, max)` 采样

```python
# 随机采样代码执行次数
total_code_executions_in_prompt: Any = (3, 10)
```

#### 4.2.3 缓存机制

- 使用 LiteLLM 混合缓存（`HybridCache`）
- 支持结果复用，避免重复计算

**实现原理**：

- **混合缓存架构**：数据保存在内存中以快速访问，同时定期（默认5分钟）保存到磁盘，避免纯磁盘缓存产生大量文件的问题
- **进程持久化**：缓存可跨运行次持久化，程序退出时自动保存
- **稳定缓存键**：修复了 LiteLLM 原生缓存的参数顺序依赖问题，通过排序确保相同请求（即使参数顺序不同）也能命中缓存

**适用场景**：

- 重试机制：服务错误重试时复用已有结果
- 分布式去重：多节点并行生成时避免重复计算
- 中断恢复：任务中断后重新运行可跳过已生成样本
- 多轮迭代：SDG 多轮生成/过滤流程中的重复调用

#### 4.2.4 多模型并行

- 支持 `num_models` 多模型并行生成
- 支持 Slurm 集群多节点分布式执行

#### 4.2.5 确定性控制 (Deterministic Control)

在合成数据生成中，确定性是实现实验可复现性和生产级稳定性的基石。

##### 1. 实现原理：基于位置的种子偏移 (Positional Seed Offsetting)

为了解决异步并发（`asyncio`）导致的乱序问题，NeMo Skills 在 **`recipes/`** 相关的生成脚本（如 `proof-gen-verification` 或 `openmathreasoning` 流程）中采用了“全局基准 + 样本偏移”的策略：

- **计算公式**：`sample_seed = random_seed + 10000 * _async_position`
- **核心逻辑**：
    - **`random_seed`**：用户定义的全局根随机源。
    - **`_async_position`**：样本在原始数据集中的绝对索引。
    - **隔离间距 (10000)**：确保不同样本的随机序列空间互不重叠，即使单样本内部进行上千次采样也能保持独立。
- **定位差异**：
    - **nemo_skills (Core)**：提供基础的生成能力，支持透传用户指定的固定种子。
    - **recipes (Production)**：作为端到端的生产流水线，为了确保大规模生成（如 Best-of-N 采样）时的统计独立性和多样性，在脚本层面显式强制执行了样本间的种子隔离逻辑。
- **价值**：解耦了执行顺序与随机序列，确保无论并发数如何变化，同一样本在相同全局种子下始终产生一致结果。

##### 2. 推理端控制策略 (Inference Determinism)

系统通过全链路配置压制 LLM 推理的概率随机性：

- **解码算法控制**：
    - **贪婪模式**：设置 `temperature=0`，模型始终选择概率最高的 Token。
    - **采样模式**：设置 `temperature > 0` 并透传计算出的 `sample_seed` 至后端（如 vLLM, OpenAI），初始化其 RNG 状态。
- **参数空间对齐**：严格固定 `top_p`、`top_k` 和 `max_tokens` 等影响候选池空间的超参数。
- **环境一致性**：通过 Docker 镜像锁定 CUDA 版本和推理框架（如 vLLM 版本），最大限度减少底层硬件浮点数累加误差导致的数值波动。

##### 3. 核心价值

- **科学复现性**：确保研究人员在不同机器、不同时间生成的合成数据集是字节级一致的。
- **增量生成安全**：支持断点续传，保证未变动样本的稳定性。
- **精准调试**：允许开发者提取特定失败样本进行本地确定性复现。


### 4.3 易用性优化

#### 4.3.1 配置灵活性

- 支持 YAML 配置文件
- 支持命令行参数覆盖
- 支持 `dry_run` 模式验证参数
- **Prompt Suffix**：支持 `prompt_suffix` 参数。可以在用户 Prompt 之后自动附加一段固定的文本（如 `"Let's think step by step."` 或具体的格式指令），在不修改基础 YAML 配置的情况下，快速实验不同的引导语对生成质量的影响。

```bash
ns --config-file inference.yaml generate --dry-run
```

#### 4.3.2 调试友好

- `print_prompt` 参数只打印 prompt 不执行生成
- `max_samples` 参数限制样本数量用于测试

```python
# 只打印第一个 prompt 用于调试
print_prompt: bool = True

# 只生成 10 个样本
max_samples: int = 10
```

#### 4.3.3 日志与监控

- 异步循环显示并发数信息
- 进度条显示生成进度
- 详细的错误回退机制

#### 4.3.4 Sandbox 集成

- 支持沙箱环境执行代码
- 支持自定义环境变量覆盖
- 基于 Flask + IPython 实现
- 支持网络隔离（可选）

**实现原理**：

- **架构**：使用 Flask 作为 HTTP 服务器，后端通过多进程启动 IPython Shell（`TerminalInteractiveShell`）执行代码
- **进程管理**：`ShellManager` 管理多个独立的 Shell 进程，每个 session 对应一个进程
  - **超时控制**：每个执行任务可设置超时时间（如30秒），超时后 Shell 进程会被强制终止并重启，防止无限卡死
  - **状态恢复**：当 Shell 进程因超时或错误重启时，客户端会记录 session 内的历史代码，重新执行这些代码来恢复之前的变量和环境，使模型可以继续使用之前定义的变量
- **状态执行**：支持有状态的交互式执行（session_id），同一 session 内的变量和导入可以保留
- **网络隔离**（可选）：通过两层防护实现
  - Layer 1：`libblockNetwork.so` 通过 `/etc/ld.so.preload` 在系统层面拦截 socket() 系统调用，阻止新进程的网络访问
  - Layer 2：Python 层 patch `socket.socket`，阻止同一进程内的 Python 代码进行网络请求
- **资源限制**：支持通过 `resource` 模块限制 CPU/内存使用
- **Lean4 深度集成**：在 `Sandbox` 中集成了针对 Lean4 形式化证明的 `proof_utils` 逻辑，可以自动判定证明的状态（Success, Tactic error, Parse error 等），支持生成经过数学逻辑校验的可运行证明。

**配置示例**：

```python
sandbox_env_overrides: Optional[List[str]] = [
    "PYTHONPATH=/custom/path",
]
```

#### 4.3.5 自定义 Stop Phrase

- 支持设置停止词
- 支持动态调整生成参数

#### 4.3.6 模型服务等待机制 (Server Wait)

在分布式集群（如 Slurm）或自动化流水线中，推理服务端与生成脚本通常并发启动，这会引发**竞态条件（Race Condition）**：

- **启动时差风险**：大型模型（如 70B+）加载权重和初始化 KV Cache 需 1-10 分钟，而 SDG 脚本加载数据集仅需数秒。
- **失败逻辑**：若无等待机制，脚本启动后立即发出大量异步请求。此时服务端网络端口尚未开放或模型尚未加载完成，会导致大量的 `Connection Refused` 错误。如果脚本重试耗尽或未捕获此类异常，会引发脚本崩溃退出，导致整个 Job 夭折并浪费已申请的 GPU 资源。
- **解决方案**：系统内置 `wait_for_server` 逻辑，在进入正式的 `async_loop` 发送请求前，执行**阻塞式轮询探测**（通过 `curl` 检查 `/health` 或 `/models` 接口）。
- **功能**：只有探测到服务端返回 `200 OK` 信号，脚本才会释放“起跑信号”并开始安全发送数据，确保了大规模生成任务的初段稳定性。


#### 4.3.7 结构化输出 (Structured Output)

为了确保合成数据的格式百分之百符合后续解析要求，系统支持强制模型输出符合特定 JSON Schema 的结果：

##### 1. 技术实现

- **定义层 (Definition)**：在 `nemo_skills/inference/structured_outputs.py` 中，利用 **Pydantic `BaseModel`** 定义输出结构。这不仅规定了字段名（如 `reasoning`, `extracted_answer`），还通过 Python 类型系统限定了数据类型（如 `Literal["yes", "no"]` 或 `int`）。
- **注册机制 (Registry)**：通过 `STRUCTURED_OUTPUTS` 字典将配置标识符映射到具体的 Pydantic 模型类，实现解耦。
- **自动转换**：在推理调用时，Pydantic 模型会被自动转换为 OpenAI/vLLM 兼容的 `response_format` 参数。

##### 2. 后端兼容性

- **全面支持**：OpenAI API、vLLM 和 SGLang 等现代推理后端均支持此特性，模型在生成 Token 时会受到语法约束（Grammar-based Decoding），从而保证输出 100% 符合 JSON 规范。
- **限制说明**：部分传统后端（如 Megatron-LM 原生服务器）或某些 Completion 接口（非 Chat 接口）可能不支持此参数。系统会在配置验证阶段进行检测，防止非法调用。

##### 3. 应用价值

- **零解析错误**：彻底消除因模型未按要求输出 JSON 导致的下游解析失败问题。
- **逻辑校验**：利用 Pydantic 的内置验证能力，可以在数据生成后的第一时间发现逻辑违例（如置信度超标或非法选项）。

## 5 目录文件结构与整体架构

### 5.1 目录文件结构

#### 5.1.1 nemo_skills/ 核心库

| 目录 | 说明 |
|------|------|
| `nemo_skills/prompt/` | Prompt 管理模块 |
| `nemo_skills/prompt/config/` | Prompt YAML 配置文件 |
| `nemo_skills/prompt/config/generic/` | 通用数据合成 prompt |
| `nemo_skills/prompt/config/lean4/` | Lean4 形式化证明 prompt |
| `nemo_skills/prompt/few_shot_examples/` | Few-shot 示例 |
| `nemo_skills/inference/` | LLM 推理层（支持 vLLM, sglang, OpenAI 等） |
| `nemo_skills/dataset/` | 数据集加载（96+ 评测基准） |
| `nemo_skills/evaluation/` | 评测管道 |
| `nemo_skills/training/data_preparation_utils/` | 数据准备工具（filters 等） |
| `nemo_skills/pipeline/` | CLI 和集群编排 |
| `nemo_skills/code_execution/` | 沙盒代码执行 |

#### 5.1.2 recipes/ 预建 Pipeline

| 目录 | 说明 |
|------|------|
| `recipes/openmathreasoning/` | 数学推理数据合成 |
| `recipes/opencodereasoning/` | 代码推理数据合成 |
| `recipes/opensciencereasoning/` | 科学推理数据合成 |
| `recipes/openreasoning/` | 开放推理数据合成 |
| `recipes/proof-gen-verification/` | 证明生成与验证 |
| `recipes/noc-reasoning-agent/` | NOC 推理智能体 |
| `recipes/libtrace/` | LibTrace 代码追踪 |

### 5.2 整体架构

```
NeMo Skills/
├── nemo_skills/                    # 核心库
│   ├── prompt/                     # Layer 1: Prompt管理
│   │   ├── config/                 # YAML配置
│   │   └── few_shot_examples/      # 示例
│   ├── inference/                  # Layer 2: 推理层
│   ├── dataset/                    # Layer 3: 数据集层
│   ├── evaluation/                 # Layer 4: 评测层
│   ├── pipeline/                   # Layer 5: 管道编排
│   └── training/                   # 训练层
│
├── recipes/                        # 预建Pipeline (SDG Recipes)
│   ├── openmathreasoning/          # 数学推理
│   ├── opencodereasoning/          # 代码推理
│   └── ...
│
└── docs/
    └── synthetic-data-generation/  # SDG文档
```

### 5.3 数据流架构

1. **Prompt层** → 加载 YAML 配置，填充模板
2. **推理层** → 调用 LLM 生成内容
3. **数据集层** → 加载/准备输入数据
4. **Filter层** → 过滤/验证生成数据
5. **输出层** → 保存为 JSONL 格式

### 5.4 关键文件

| 文件路径 | 功能描述 |
|---------|---------|
| `nemo_skills/prompt/utils.py` | PromptConfig, FewShotExamplesConfig 核心类 |
| `nemo_skills/inference/generate.py` | 核心生成逻辑 |
| `nemo_skills/pipeline/generate.py` | 管道生成逻辑 |
| `nemo_skills/training/data_preparation_utils/filters.py` | 数据过滤器实现 |
| `recipes/*/pipeline/*.py` | 各 Recipe 的生成脚本 |
| `nemo_skills/code_execution/sandbox.py` | 沙盒代码执行环境 |