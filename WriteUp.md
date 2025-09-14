# A Strategic Approach to Marketing Mix Modeling

### 1. My Choices in Data Preparation

My approach to data preparation was guided by the principle of creating a realistic and robust foundation for the model.

* **Choice for Modeling Time:** Rather than using simple dummy variables, I chose to model **seasonality** with a set of **Fourier terms**. This is a more flexible and sophisticated choice that allows the model to capture complex seasonal patterns without being rigidly tied to specific months or quarters. For the long-term **trend**, I opted for a simple linear time index, which is a standard and effective choice for capturing consistent growth.

* **Choice for Modeling Marketing Effects:** I chose to transform the raw marketing spend data to reflect real-world dynamics.
    * **Adstock:** I implemented a geometric **adstock** transformation. This choice reflects the belief that advertising's impact lingers over time and is crucial for correctly attributing sales that occur after a campaign has ended.
    * **Saturation:** I chose a **logarithmic transformation** to model diminishing returns. This was a key decision to ensure the model understands that the hundredth dollar spent on a channel has less impact than the first, preventing an overestimation of the value of high-spend campaigns.
    * **Scaling:** I decided to standardize all features to ensure that the model would evaluate each driver based on its relative impact, not its absolute scale.

---

### 2. My Modeling Approach

My goal was to select a modeling framework that prioritized interpretability and reliability.

* **Choice of Model:** I selected **Ridge Regression**. This was a deliberate choice over more complex "black-box" models (like gradient boosting) because its linear nature provides clear, understandable coefficients. This interpretability is essential for an MMM project where the "why" is more important than just the prediction. Furthermore, Ridge's regularization mechanism is an effective choice for handling the natural correlation that exists between different marketing activities.

* **Choice of Hyperparameters:** The model's key hyperparameter (`alpha`) was not chosen arbitrarily. I made the choice to use a **GridSearch cross-validation** process, which systematically finds the optimal parameter value, ensuring the model is well-tuned and not subject to manual bias.

* **Choice of Validation Strategy:** The most critical choice here was to use a **`TimeSeriesSplit`**. For any time-dependent data, random cross-validation is invalid. My choice to use a rolling, time-respecting validation scheme was fundamental to building a model that could be trusted to perform on future, unseen data.

---

### 3. My Approach to Causal Framing

The project brief explicitly required a causal perspective. My choices directly reflect this requirement.

* **Choice to Address Mediation:** I chose not to use a standard, single-equation model, as this would have ignored the specified causal path and led to incorrect conclusions. Instead, I made the decision to implement a **two-stage regression model**. This was a direct structural choice to explicitly model the assumption that social media influences Google spend.

* **Choice to Prevent Leakage:** The two-stage structure was chosen specifically to prevent "back-door" paths where the effect of social media could leak and be wrongly attributed to Google. By modeling the mediator first and using its residuals in the final model, I ensured that the influence of each social channel was estimated in a way that was consistent with the provided causal graph.

---

### 4. My Choices in Diagnostics

A model is only useful if it is reliable. My diagnostic choices were made to thoroughly vet the model's performance and stability.

* **Choice of Performance Metrics:** I chose to evaluate the model on **out-of-sample** data, which is the gold standard for assessing predictive power. The chosen metrics (R-squared and MAPE) provide a holistic view of both the model's explanatory power and its real-world prediction error.

* **Choice of Stability Checks:** I made the choice to perform a **residual analysis**. This is a classic and essential diagnostic check. By examining the model's errors, I could confirm that they were random and unbiased, which provides confidence in the model's underlying statistical assumptions.

* **Choice of Sensitivity Analysis:** I chose to go beyond standard performance metrics and conduct a sensitivity analysis on key business levers. Specifically, I decided to quantify the model's sensitivity to **promotions** and **price changes**. This choice transforms the model from a simple predictive tool into a strategic simulator.

---

### 5. My Approach to Insights & Recommendations

My final choices were centered on translating the model's outputs into a clear and defensible strategic narrative.

* **Choice of Interpretation:** I made the choice to ground my interpretation in the model's robust outputs, such as the calculated ROI for each channel and the price elasticity. My defense of the interpretation rests on the careful, deliberate choices made in the preceding four stages.

* **Choice of Recommendations:** The recommendations I derived are a direct consequence of the model's findings. Rather than generic advice, the model allows for specific, data-driven recommendations. My choice was to focus on the most impactful strategic levers the model identified, such as opportunities for budget re-allocation and potential adjustments to pricing strategy.

* **Choice to Identify Risks:** I made the choice to explicitly state the model's limitations. Any model is a simplification of reality, and I felt it was crucial to acknowledge that its perspective is based solely on the provided historical data and does not account for external market dynamics.
