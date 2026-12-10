---
title: Glossary
layout: null
tab: true
order: 3
tags: related-tag
---

This glossary defines commonly used machine learning and machine learning
security terms. Use the alphabetical index below to jump to a section, or link
directly to an individual entry using its anchor.

[A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i)
[J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [Q](#q) [R](#r)
[S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z)

---

## A {#a}

### Activation function {#activation_function}

Mathematical function applied to the output of a neuron to introduce
non-linearity and enable a neural network to learn complex relationships.

### Adversarial attack {#adversarial_attack}

Type of attack which seeks to trick machine learning models into misclassifying
inputs by maliciously tampering with input data.

### Adversarial example {#adversarial_example}

An input that has been deliberately modified, often imperceptibly, so that a
machine learning model produces an incorrect or attacker-chosen output.

### Adversarial robustness {#adversarial_robustness}

The ability of a machine learning model to maintain acceptable performance when
presented with adversarial examples or other deliberately crafted inputs.

### Algorithm {#algorithm}

A finite sequence of well-defined instructions or rules used to solve a problem
or perform a computation.

### Artificial intelligence (AI) {#artificial_intelligence}

The field of computer science concerned with building systems that perform tasks
normally requiring human intelligence, such as reasoning, learning, and
decision-making.

### Artificial neural network {#artificial_neural_network}

A computing system inspired by biological neural networks, consisting of
interconnected layers of nodes that learn patterns from data.

### Attack surface {#attack_surface}

The set of entry points and resources through which an attacker can interact
with or influence a system, including model inputs, APIs, training pipelines,
and dependencies.

### AUC (Area Under the ROC Curve) {#auc}

A performance metric that summarizes the ability of a classifier to distinguish
between classes across all classification thresholds.

### Autoencoder {#autoencoder}

An unsupervised neural network trained to reconstruct its input through a
compressed representation, commonly used for dimensionality reduction, anomaly
detection, and feature learning.

## B {#b}

### Backdoor {#backdoor}

A hidden behaviour intentionally introduced into a model or system that is
activated by a specific trigger while otherwise appearing to operate normally.

### Backpropagation {#backpropagation}

An algorithm for training neural networks that computes the gradient of the loss
function with respect to each model parameter by propagating errors backwards
through the network.

### Baseline {#baseline}

A reference model, measurement, or set of results used to compare and evaluate
the performance of another model or security control.

### Batch {#batch}

A group of training examples processed together during a single parameter
update.

### Batch normalization {#batch_normalization}

A technique that normalizes the inputs to a layer within each batch to improve
the stability and speed of neural network training.

### Bias {#bias}

A systematic deviation from a true value or expected result; in machine learning
it may arise from model assumptions, data collection, or data imbalance and can
lead to unfair or incorrect predictions.

### Binary classification {#binary_classification}

A classification task in which each input is assigned to one of two possible
classes.

### Black-box attack {#black_box_attack}

An attack in which the adversary can only observe the inputs and outputs of a
model and has no access to its internal parameters, architecture, or training
data.

### Boosting {#boosting}

An ensemble technique that combines several weak learners sequentially, with
each new learner focusing on the errors of the previous ones.

## C {#c}

### Class {#class}

A category or label that a classification model assigns to an input.

### Classification {#classification}

Process of arranging things in groups which are distinct from each other, and
are separated by clearly determined lines of demarcation.

### Classifier {#classifier}

A machine learning model that assigns inputs to predefined classes or
categories.

### Clean-label attack {#clean_label_attack}

A data poisoning attack in which malicious training samples remain correctly
labelled but are crafted to influence the model's behaviour.

### Clustering {#clustering}

An unsupervised learning technique that groups similar data points together
based on their features.

### Concept drift {#concept_drift}

A change over time in the statistical properties of the data a model is trained
on or receives in production, which can cause model performance to degrade.

### Confusion matrix {#confusion_matrix}

A table that summarizes the performance of a classification model by comparing
predicted classes with actual classes.

### Convolutional neural network (CNN) {#convolutional_neural_network}

A neural network architecture that uses convolutional layers to learn spatial
patterns, commonly applied to images and other grid-like data.

### Cost function {#cost_function}

See: [Loss function](#loss_function).

### Cross-validation {#cross_validation}

A model evaluation technique that repeatedly splits data into training and
validation sets to estimate how well a model generalizes.

## D {#d}

### Data augmentation {#data_augmentation}

A technique that creates additional training examples by applying
transformations such as rotation, cropping, or noise to existing data.

### Data labeling {#data_labeling}

Process of assigning tags or categories to each data point in a dataset.

### Data leakage {#data_leakage}

The unintended exposure or use of information that should not be available
during training or inference, such as test data, future data, or sensitive
records.

### Data poisoning {#data_poisoning}

Type of attack that inject poisoning samples into the data.

### Dataset {#dataset}

A structured collection of data used for training, validating, testing, or
operating a machine learning model.

### Decision boundary {#decision_boundary}

The surface in feature space that separates the regions assigned to different
classes by a model.

### Decision tree {#decision_tree}

A model that makes predictions by following a tree-like sequence of decisions
based on input features.

### Deep learning {#deep_learning}

Family of machine learning methods based on artificial neural networks with long
chains of learnable causal links between actions and effects.

### Denial of service (DoS) {#denial_of_service}

An attack that attempts to make a system or service unavailable to legitimate
users by exhausting resources or disrupting normal operation.

### Differential privacy {#differential_privacy}

A privacy technique that adds carefully calibrated noise to data or computations
so that individual records cannot be reliably identified.

### Dimensionality reduction {#dimensionality_reduction}

The process of reducing the number of features in a dataset while preserving as
much relevant information as possible.

### Dropout {#dropout}

A regularization technique that randomly disables a proportion of neurons during
training to reduce overfitting.

## E {#e}

### Early stopping {#early_stopping}

A regularization technique that stops training when performance on a validation
set stops improving, helping to prevent overfitting.

### Embedding {#embedding}

A dense numerical vector that represents an object such as a word, image, or
user in a form suitable for machine learning.

### Ensemble {#ensemble}

See: [Model ensemble](#model_ensemble).

### Epoch {#epoch}

A complete pass through the entire training dataset during model training.

### Evaluation metric {#evaluation_metric}

A quantitative measure used to assess how well a model performs on a given task.

### Evasion attack {#evasion_attack}

An adversarial attack performed at inference time in which a malicious input is
crafted to avoid detection or cause misclassification.

### Explainability {#explainability}

The degree to which the behaviour and decisions of a machine learning model can
be understood and explained by humans.

## F {#f}

### F1 score {#f1_score}

A performance metric for classification that is the harmonic mean of precision
and recall.

### False negative {#false_negative}

A case in which a model incorrectly predicts the negative class for an input
that actually belongs to the positive class.

### False positive {#false_positive}

A case in which a model incorrectly predicts the positive class for an input
that actually belongs to the negative class.

### Feature {#feature}

An individual measurable property or characteristic of data that is used as
input to a machine learning model.

### Feature engineering {#feature_engineering}

The process of using domain knowledge to create, transform, or select features
that improve model performance.

### Feature extraction {#feature_extraction}

The process of deriving new features from raw data, often automatically using
techniques such as neural networks.

### Feature selection {#feature_selection}

The process of choosing a subset of relevant features to use in a model.

### Federated learning {#federated_learning}

A distributed machine learning approach in which multiple participants train a
shared model without exchanging their raw data.

### Few-shot learning {#few_shot_learning}

A machine learning setting in which a model learns to perform a task from only a
small number of labelled examples.

### Fine-tuning {#fine_tuning}

The process of further training a pretrained model on a smaller, task-specific
dataset to adapt it to a particular use case.

### Foundation model {#foundation_model}

A large model pretrained on broad, unlabelled data that can be adapted to a wide
range of downstream tasks.

### Fuzzing {#fuzzing}

An automated software testing technique that provides invalid, unexpected, or
random inputs to discover defects and security vulnerabilities.

## G {#g}

### Generalization {#generalization}

The ability of a machine learning model to perform well on data it has not seen
during training.

### Generative adversarial network (GAN) {#generative_adversarial_network}

A generative model consisting of a generator and a discriminator that are
trained together, with the generator learning to produce realistic synthetic
data.

### Generative model {#generative_model}

A model that learns the underlying distribution of data and can generate new
samples similar to the training data.

### Gradient {#gradient}

A vector of partial derivatives that indicates the direction and rate of change
of a function, used to update model parameters during training.

### Gradient descent {#gradient_descent}

An optimization algorithm that iteratively updates model parameters in the
direction that reduces the loss function.

### Gray-box attack {#gray_box_attack}

An attack in which the adversary has partial knowledge of a model, such as its
architecture or some of its parameters.

### Ground truth {#ground_truth}

The correct or reference answer for a data point, used to evaluate model
predictions.

### Guardrails {#guardrails}

Controls and safeguards around a machine learning system that constrain its
inputs and outputs to reduce harmful, unsafe, or unintended behaviour.

## H {#h}

### Hallucination {#hallucination}

A plausible but incorrect or unsupported output generated by a model, especially
a large language model.

### Hidden layer {#hidden_layer}

A layer between the input and output layers of a neural network that learns
intermediate representations.

### Homomorphic encryption {#homomorphic_encryption}

A form of encryption that allows computations to be performed on encrypted data
without first decrypting it.

### Human-in-the-loop {#human_in_the_loop}

A process in which humans review, approve, or correct machine learning decisions
as part of an operational workflow.

### Hyperparameter {#hyperparameter}

A configuration value that is set before training and controls aspects of the
model or training process, such as learning rate or tree depth.

### Hyperparameter tuning {#hyperparameter_tuning}

The process of searching for the hyperparameter values that produce the best
model performance.

## I {#i}

### Imbalanced dataset {#imbalanced_dataset}

A dataset in which the distribution of classes is significantly skewed, so that
some classes have far more examples than others.

### Inference {#inference}

The process of using a trained machine learning model to make predictions or
generate outputs for new inputs.

### Input Validation {#input_validation}

Input validation is a technique for checking potentially dangerous inputs in
order to ensure that the inputs are safe for processing within the code, or when
communicating with other components.

### Instance {#instance}

A single data point or example in a dataset.

### Interpretability {#interpretability}

The extent to which a human can understand the reasons behind a model's
predictions or behaviour.

### Intrusion Detection Systems (IDS) {#ids}

Security service that monitors and analyzes network or system events for the
purpose of finding, and providing real-time or near real-time warning of,
attempts to access system resources in an unauthorized manner.

### Intrusion Prevention System (IPS) {#ips}

System that can detect an intrusive activity and can also attempt to stop the
activity, ideally before it reaches its targets.

### Isolation forest {#isolation_forest}

An unsupervised anomaly detection algorithm that isolates observations by
randomly partitioning the data.

### Iteration {#iteration}

One complete update of a model's parameters during training, typically using one
batch of data.

## J {#j}

### Jaccard index {#jaccard_index}

A similarity measure that compares two sets by dividing the size of their
intersection by the size of their union.

### Jailbreaking {#jailbreaking}

The act of crafting inputs, often prompts, that bypass the safety controls or
intended restrictions of a machine learning system.

## K {#k}

### K-means clustering {#k_means_clustering}

An unsupervised clustering algorithm that partitions data into k groups by
repeatedly assigning points to the nearest cluster centroid.

### K-nearest neighbors (KNN) {#k_nearest_neighbors}

A supervised learning algorithm that classifies an input based on the labels of
its k nearest training examples.

### Kernel {#kernel}

A function that computes similarity between data points and enables algorithms
such as support vector machines to operate in higher-dimensional spaces.

### Knowledge distillation {#knowledge_distillation}

A technique in which a smaller student model is trained to reproduce the
behaviour of a larger teacher model.

## L {#l}

### Label {#label}

The target value or category assigned to a data point in supervised learning.

### Large language model (LLM) {#large_language_model}

A foundation model trained on large amounts of text that can understand and
generate natural language.

### Latent space {#latent_space}

A compressed, learned representation space in which similar data points are
located close to one another.

### Layer {#layer}

A collection of neurons or operations in a neural network that transforms its
input into a new representation.

### Learning rate {#learning_rate}

A hyperparameter that controls the size of the steps taken when updating model
parameters during training.

### Linear regression {#linear_regression}

A supervised learning method that models the relationship between input features
and a continuous target variable using a linear function.

### Logistic regression {#logistic_regression}

A supervised classification method that models the probability of class
membership using the logistic function.

### Long short-term memory (LSTM) {#long_short_term_memory}

A type of recurrent neural network architecture designed to capture long-range
dependencies in sequential data.

### Loss function {#loss_function}

A function that measures the difference between a model's predictions and the
true target values during training.

## M {#m}

### Machine learning (ML) {#machine_learning}

A field of artificial intelligence in which systems learn patterns from data and
improve their performance on a task without being explicitly programmed for
every case.

### Membership inference attack {#membership_inference_attack}

An attack that attempts to determine whether a specific data record was used to
train a machine learning model.

### Misclassification {#misclassification}

An incorrect prediction in which a model assigns an input to the wrong class.

### MLOps {#mlops}

The selection, application, interpretation, deployment, and maintenance of
machine learning models within an AI-enabled system.

### Model {#model}

Detailed description or scaled representation of one component of a larger
system that can be created, operated, and analyzed to predict actual operational
characteristics of the final produced component.

### Model card {#model_card}

A document that describes a model's intended use, performance, limitations, and
ethical considerations.

### Model drift {#model_drift}

The degradation of a model's performance over time as the relationship between
inputs and outputs changes.

### Model ensemble {#model_ensemble}

Art of combining a diverse set of learners (individual models) together to
improvise on the stability and predictive power of the model.

### Model extraction {#model_extraction}

An attack that reconstructs or approximates a target model by querying it and
training a substitute model on the observed input-output pairs.

### Model inversion attack {#model_inversion_attack}

An attack that attempts to reconstruct sensitive training data or infer
properties of the training data from a model's outputs.

### Model poisoning {#model_poisoning}

An attack that compromises a model by manipulating its training process or
training data so that it behaves maliciously or incorrectly.

### Model skewing {#model_skewing}

An attack that manipulates training data or feedback to shift a model's
behaviour in a way that benefits the adversary.

### Model stealing {#model_stealing}

See: [Model extraction](#model_extraction).

### Multi-class classification {#multi_class_classification}

A classification task in which each input is assigned to one of three or more
classes.

## N {#n}

### Naive Bayes {#naive_bayes}

A probabilistic classifier based on Bayes' theorem that assumes features are
conditionally independent given the class.

### Natural language processing (NLP) {#natural_language_processing}

A field of artificial intelligence concerned with enabling computers to
understand, interpret, and generate human language.

### Neural network {#neural_network}

See: [Artificial neural network](#artificial_neural_network).

### Neuron {#neuron}

A computational unit in a neural network that combines weighted inputs, applies
an activation function, and passes the result to subsequent layers.

### Noise {#noise}

Random or irrelevant variation in data that can obscure patterns or be
deliberately added to protect privacy or test robustness.

### Normalization {#normalization}

The process of scaling feature values to a common range or distribution to
improve model training and stability.

## O {#o}

### Obfuscation {#obfuscation}

Defense mechanism in which details of the model or training data are kept secret
by adding a large amount of valid but useless information to a data store.

### One-hot encoding {#one_hot_encoding}

A method of representing categorical variables as binary vectors in which only
the active category is set to one.

### Online learning {#online_learning}

A machine learning approach in which a model is updated continuously as new data
arrives rather than being trained once on a fixed dataset.

### Outlier {#outlier}

A data point that differs significantly from most other observations in a
dataset.

### Output integrity attack {#output_integrity_attack}

An attack that manipulates or falsifies the outputs of a machine learning system
in order to mislead downstream consumers or processes.

### Overfitting {#overfitting}

Overfitting is when a statistical model begins to describe the random error in
the data rather than the relationships between variables. This occurs when the
model is too complex.

### Oversampling {#oversampling}

A technique for handling imbalanced data by increasing the number of examples in
underrepresented classes.

## P {#p}

### Parameter {#parameter}

A value learned by a model during training, such as a weight or bias in a neural
network.

### Perturbation {#perturbation}

Noise added to an input sample.

### Pipeline {#pipeline}

A sequence of data processing, feature engineering, training, and deployment
steps used to build and operate a machine learning system.

### Poisoning {#poisoning}

See: [Data poisoning](#data_poisoning) and
[Model poisoning](#model_poisoning).

### Precision {#precision}

A classification metric that measures the proportion of positive predictions
that are actually correct.

### Prediction {#prediction}

The output produced by a machine learning model for a given input.

### Preprocessing {#preprocessing}

The process of cleaning, transforming, and preparing raw data before it is used
to train or run a model.

### Principal component analysis (PCA) {#principal_component_analysis}

A dimensionality reduction technique that transforms data into a smaller set of
uncorrelated components that capture the most variance.

### Privacy-preserving machine learning {#privacy_preserving_machine_learning}

A set of techniques for training and operating machine learning models while
protecting the privacy of the data and individuals involved.

### Prompt injection {#prompt_injection}

An attack in which malicious instructions are embedded in input to a language
model in order to override its intended instructions or safety controls.

### Pruning {#pruning}

The process of removing unnecessary parameters, neurons, or branches from a
model to reduce its size and computational cost.

## Q {#q}

### Q-learning {#q_learning}

A reinforcement learning algorithm that learns the value of taking an action in
a given state without requiring a model of the environment.

### Quantization {#quantization}

The process of reducing the numerical precision of a model's parameters or
computations to make it smaller and faster.

### Query {#query}

A request sent to a machine learning model or system to obtain a prediction,
explanation, or other output.

## R {#r}

### Recall {#recall}

A classification metric that measures the proportion of actual positive cases
that the model correctly identifies.

### Recurrent neural network (RNN) {#recurrent_neural_network}

A neural network architecture with connections that form cycles, allowing it to
process sequential data by retaining information from previous steps.

### Red teaming {#red_teaming}

A structured adversarial testing process in which a team attempts to discover
weaknesses, failures, or harmful behaviours in a system.

### Regression {#regression}

A supervised learning task in which the model predicts a continuous numerical
value.

### Regularisation {#regularisation}

Controlling model complexity by adding information in order to solve ill-posed
problems or to prevent overfitting.

### Reinforcement learning (RL) {#reinforcement_learning}

A machine learning paradigm in which an agent learns to take actions by
receiving rewards or penalties from an environment.

### Retrieval-augmented generation (RAG) {#retrieval_augmented_generation}

A technique that combines a language model with an external retrieval system so
that generated responses can be grounded in retrieved information.

### Reward hacking {#reward_hacking}

A failure mode in reinforcement learning or AI systems in which an agent
exploits flaws in a reward signal to achieve high reward without meeting the
intended goal.

### Risk {#risk}

The potential for a threat to exploit a vulnerability and cause harm to an
organization, system, or individual.

### Robustness {#robustness}

The ability of a model or system to maintain correct or acceptable behaviour
when exposed to noise, adversarial inputs, or changing conditions.

### ROC curve {#roc_curve}

A plot of true positive rate against false positive rate at various
classification thresholds, used to evaluate classifier performance.

## S {#s}

### Sample {#sample}

A single observation or data point drawn from a larger population or dataset.

### Self-supervised learning {#self_supervised_learning}

A learning approach in which a model is trained on unlabelled data using
automatically generated supervisory signals.

### Semi-supervised learning {#semi_supervised_learning}

A learning approach that combines a small amount of labelled data with a larger
amount of unlabelled data.

### Shadow model {#shadow_model}

A surrogate model trained to mimic a target model, often used in membership
inference and model extraction attacks.

### SHAP (SHapley Additive exPlanations) {#shap}

An explainability method that assigns each feature a contribution to a model's
prediction based on cooperative game theory.

### Spam {#spam}

The abuse of electronic messaging systems to indiscriminately send unsolicited
bulk messages.

### Stochastic gradient descent (SGD) {#stochastic_gradient_descent}

An optimization algorithm that updates model parameters using the gradient
computed from a small random subset of training data.

### Stratified sampling {#stratified_sampling}

A sampling method that preserves the proportions of different classes or groups
when splitting a dataset.

### Supervised learning {#supervised_learning}

A machine learning paradigm in which a model learns from labelled input-output
examples.

### Supply chain attack {#supply_chain_attack}

An attack that compromises a system by targeting its dependencies, tools,
components, or third-party services.

### Support vector machine (SVM) {#support_vector_machine}

A supervised learning algorithm that finds a decision boundary maximizing the
margin between classes.

### Synthetic data {#synthetic_data}

Artificially generated data that mimics the statistical properties of real data
and can be used for training, testing, or privacy protection.

## T {#t}

### Target variable {#target_variable}

The output value or label that a supervised learning model is trained to
predict.

### Test set {#test_set}

A portion of data held back from training and used to evaluate a model's final
performance.

### Threshold {#threshold}

A cutoff value used to convert a model's continuous score or probability into a
discrete decision or class.

### Tokenization {#tokenization}

The process of splitting text or other data into smaller units, called tokens,
for processing by a model.

### Training {#training}

The process of fitting a machine learning model to data by adjusting its
parameters to minimize a loss function.

### Training set {#training_set}

The portion of data used to train a machine learning model.

### Transfer learning {#transfer_learning}

A technique in which knowledge learned from one task or dataset is reused to
improve learning on a different but related task.

### Transformer {#transformer}

A neural network architecture based on self-attention that is widely used for
natural language processing and other sequence tasks.

### Trojan attack {#trojan_attack}

An attack that implants a hidden malicious behaviour in a model, activated by a
specific trigger while the model appears normal otherwise.

### True negative {#true_negative}

A case in which a model correctly predicts the negative class for an input that
belongs to the negative class.

### True positive {#true_positive}

A case in which a model correctly predicts the positive class for an input that
belongs to the positive class.

## U {#u}

### Uncertainty {#uncertainty}

The degree to which a model's prediction or estimate is unknown or unreliable,
often arising from limited data or model limitations.

### Underfitting {#underfitting}

Underfitting is when a data model is unable to capture the relationship between
the input and output variables accurately, generating a high error rate on both
the training set and unseen data.

### Unlabeled data {#unlabeled_data}

Data that has no associated target labels and is often used in unsupervised or
semi-supervised learning.

### Unsupervised learning {#unsupervised_learning}

A machine learning paradigm in which a model learns patterns from data without
labelled examples.

### Upsampling {#upsampling}

The process of increasing the number of samples in a dataset, often by
duplicating or generating examples from minority classes.

## V {#v}

### Validation set {#validation_set}

A portion of data used to tune model hyperparameters and monitor performance
during training.

### Vanishing gradient {#vanishing_gradient}

A training problem in deep neural networks in which gradients become extremely
small as they are propagated backwards, slowing or preventing learning.

### Variance {#variance}

The sensitivity of a model's predictions to changes in the training data; high
variance is associated with overfitting.

### Variational autoencoder (VAE) {#variational_autoencoder}

A generative model that learns a probabilistic latent representation of data and
can generate new samples from it.

### Vector {#vector}

An ordered collection of numbers used to represent data, features, or
embeddings.

### Vulnerability {#vulnerability}

A weakness in a system, model, or process that can be exploited by a threat actor
to cause harm.

## W {#w}

### Watermarking {#watermarking}

The process of embedding a detectable marker in data, a model, or generated
content to establish ownership or provenance.

### Weak supervision {#weak_supervision}

A learning approach that uses noisy, incomplete, or imprecise labels instead of
fully accurate manual annotations.

### Weight {#weight}

A learnable parameter in a model that determines the strength of the connection
between inputs or neurons.

### White-box attack {#white_box_attack}

An attack in which the adversary has full knowledge of a model's architecture,
parameters, and training data.

### Word embedding {#word_embedding}

A vector representation of words that captures semantic relationships and is
learned from text data.

## X {#x}

### XAI (Explainable Artificial Intelligence) {#xai}

A set of methods and techniques that make the behaviour and decisions of
artificial intelligence systems understandable to humans.

### XGBoost {#xgboost}

A gradient boosting algorithm and library widely used for tabular machine
learning tasks.

## Y {#y}

### YOLO (You Only Look Once) {#yolo}

A family of real-time object detection models that predict bounding boxes and
class probabilities in a single pass through a neural network.

## Z {#z}

### Z-score normalization {#z_score_normalization}

A normalization technique that transforms values so that they have a mean of
zero and a standard deviation of one.

### Zero-day attack {#zero_day_attack}

An attack that exploits a previously unknown vulnerability for which no patch or
defence is yet available.

### Zero-shot learning {#zero_shot_learning}

A machine learning setting in which a model can perform a task or recognize
classes without having seen any labelled examples for them.
