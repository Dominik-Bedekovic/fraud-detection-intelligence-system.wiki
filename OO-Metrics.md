# OO Metrics - Analysis & Refactoring: PredictionService

This report evaluates the `PredictionService` class using the metrics and architectural concepts from our OOP metrics course, specifically focusing on **Cyclomatic Complexity (MVG)**, **Cohesion**, and **Coupling**.

---

## 1. Cyclomatic Complexity (MVG)

Cyclomatic Complexity measures the number of linear independent paths through a section of code. We will map out and analyze our most complex method: `predict_fraud_batch`.

### Code Mapping:
We assign colored execution nodes to each logical step of the method:

```python
def predict_fraud_batch(self, df: pd.DataFrame) -> list:
    # Node 1 (Green): Initialization
    probabilities = self.loader.predict_batch(df)
    results = []

    # Node 2 (Red): Loop Condition
    for prob in probabilities:

        # Node 3 (Yellow): Loop Body / Evaluation
        results.append({
            "fraud_probability": round(float(prob) * 100, 2),
            "is_fraud": bool(prob >= self.loader.threshold)
        })

    # Node 4 (Black): Return statement
    return results
```

### Control Flow Graph (CFG):
Below is the visual flow of execution based on our mapped nodes:

```mermaid
graph TD
    P((P)) --> 1((1))
    1 --> 2((2))
    2 -->|Next Element| 3((3))
    3 --> 2
    2 -->|Loop Finished| 4((4))
    4 --> K((K))

    style P fill:#4f4f4f,stroke:#333,stroke-width:2px,color:#fff
    style 1 fill:#2ca02c,stroke:#333,stroke-width:2px,color:#fff
    style 2 fill:#d62728,stroke:#333,stroke-width:2px,color:#fff
    style 3 fill:#bcbd22,stroke:#333,stroke-width:2px,color:#fff
    style 4 fill:#000000,stroke:#333,stroke-width:2px,color:#fff
    style K fill:#4f4f4f,stroke:#333,stroke-width:2px,color:#fff
```

### Calculating Complexity:
1.  **Formula 1 (Graph Theory):**
    $$V(G) = E - N + 2 \times p$$
    *   Edges ($E$) = $6$ (P $\to$ 1, 1 $\to$ 2, 2 $\to$ 3, 3 $\to$ 2, 2 $\to$ 4, 4 $\to$ K)
    *   Nodes ($N$) = $6$ (P, 1, 2, 3, 4, K)
    *   Connected Components ($p$) = $1$
    $$V(G) = 6 - 6 + 2 \times 1 = 2$$

2.  **Formula 2 (Simplified Predicate Counting):**
    $$V(G) = 1 + \text{number of branches/loops}$$
    *   We have exactly $1$ loop (`for` statement).
    $$V(G) = 1 + 1 = 2$$

Both calculation methods yield a complexity of **2**, which is well below the maximum recommended limit of **10**.

### Independent Paths:
*   **Path 1 (Empty list / No loop iterations):** `P -> 1 -> 2 -> 4 -> K`
*   **Path 2 (Loop executed):** `P -> 1 -> 2 -> 3 -> 2 -> 4 -> K`

---

## 2. Cohesion Analysis

Cohesion measures how closely the internal elements of a class belong together. 

### Before Refactoring:
In our original code, `PredictionService` mixed two different responsibilities: calling the ML engine and formatting/parsing the output dictionary. This caused duplicate formatting logic to be scattered across both `predict_fraud` and `predict_fraud_batch`.

```mermaid
graph TD
    subgraph "PredictionService"
        direction TB
        A((self.loader))
        B((predict_fraud))
        C((predict_fraud_batch))
        D((Format Logic 1))
        E((Format Logic 2))
        
        B --- A
        C --- A
        B --- D
        C --- E
    end
```

### After Refactoring:
By extracting the dictionary formatting and threshold logic into a single private helper method (`_format_prediction`), we unified the responsibilities. All prediction methods now delegate formatting to this single node, increasing internal cohesion.

```mermaid
graph TD
    subgraph "PredictionService (After)"
        direction TB
        A((self.loader))
        B((_format_prediction))
        C((predict_fraud))
        D((predict_fraud_batch))
        
        C --- A
        D --- A
        C --- B
        D --- B
        B --- A
    end
```

---

## 3. Coupling Analysis

Coupling measures how much independent classes rely on each other's internal structures. 

### Before Refactoring (High Coupling):
In the original design, `PredictionService` was tightly coupled to the internals of the `ModelLoader` class because it directly accessed `self.loader.threshold` in multiple public methods to perform comparisons.

```mermaid
graph LR
    subgraph "PredictionService Class"
        direction TB
        Single["predict_fraud()"]
        Batch["predict_fraud_batch()"]
    end
    subgraph "ModelLoader Class"
        direction TB
        Threshold(("threshold"))
        Predict["predict()"]
        PredictBatch["predict_batch()"]
    end
    Single -->|Directly reads threshold| Threshold
    Batch -->|Directly reads threshold| Threshold
    Single -->|Calls| Predict
    Batch -->|Calls| PredictBatch
```

### After Refactoring (Low Coupling):
By isolating the threshold lookup and dictionary construction inside our single private helper method (`_format_prediction`), the public interface methods (`predict_fraud` and `predict_fraud_batch`) no longer need to know about or access the loader's `threshold` property directly. This encapsulates the dependency, making the public API robust to any future changes in how thresholds are managed or fetched.

```mermaid
graph LR
    subgraph "PredictionService Class"
        direction TB
        Single["predict_fraud()"]
        Batch["predict_fraud_batch()"]
        Helper["_format_prediction()"]
    end
    subgraph "ModelLoader Class"
        direction TB
        Threshold(("threshold"))
        Predict["predict()"]
        PredictBatch["predict_batch()"]
    end
    Single -->|Calls| Predict
    Batch -->|Calls| PredictBatch
    Single -->|Delegates| Helper
    Batch -->|Delegates| Helper
    Helper -->|Isolated read of threshold| Threshold
```

---

## 4. Refactored Code & Metrics Comparison

Here is the clean, refactored implementation:

```python
class PredictionService:
    def __init__(self, loader: ModelLoader):
        self.loader = loader

    def _format_prediction(self, probability: float) -> dict:
        """Centralized helper method to format predictions and evaluate thresholds."""
        return {
            "fraud_probability": round(float(probability) * 100, 2),
            "is_fraud": bool(probability >= self.loader.threshold),
        }

    def predict_fraud(self, transaction_data: dict) -> dict:
        probability = self.loader.predict(transaction_data)
        return self._format_prediction(probability)

    def predict_fraud_batch(self, df: pd.DataFrame) -> list:
        probabilities = self.loader.predict_batch(df)
        return [self._format_prediction(prob) for prob in probabilities]
```

### Metric Verification:

| Metric | Before Refactor | After Refactor | Target / Goal |
| :--- | :---: | :---: | :---: |
| **NOMT** (Number of Methods) | 3 | 4 | Keep low and focused |
| **UWCS** (Unweighted Class Size) | 4 | 5 | < 100 |
| **v(G) `predict_fraud_batch`** | 2 | 1 | < 10 |
| **Average Complexity (AVCC)** | 1.33 | 1.25 | Keep as low as possible |
| **LCOM** (Lack of Cohesion) | 0.0 | 0.0 | < 1.0 (Lower is better) |

**Conclusion:**
Refactoring the code removed duplicate logic and successfully isolated our external class dependencies. While the number of methods slightly increased, the overall average complexity dropped, and we achieved a cleaner, highly cohesive, and loosely coupled design.