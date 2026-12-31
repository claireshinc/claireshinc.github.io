---
layout: post
title:  "Activation Patching"
date:   2026-12-31
topic: cs
---

Notes on "How to use and interpret activation patching" (Heimersheim and Nanda, 2024) 

![Activation Patching 1](/assets/img/2.png)

https://arxiv.org/pdf/2404.15255v1 

1. Activation patching is a widely used technique replacing internal activations of a neural net with activations cached from another run unlike ablation where activations are zeroed out. 
- e.g. How does the model complete the prompt “The Colosseum is in” with the answer “Rome”? 
    - Choose two similar prompts (“The Colosseum is in” and “The Louvre is in” to vary the landmark but control for everything else.) & which model activations to patch (e.g. MLP outputs).
    - Source activation: Run models with first prompt and save internal activations 
    - Destination activation: Run the model with the second prompt; overwrite the selected internal activations with the previously saved ones; see how model output changes. (observe change in the output logits for "Paris" and "Rome") 
    - E.g. “The Colosseum is in” and “The Louvre is in” to vary the landmark but control for everything else.

2. Patching has two modes: exploratory to generate hypothesis and confirmatory to test them. 
- Exploratory mode intervenes on one component at a time to generate hypotheses; get an idea of which parts of a model are involved in the task in question. 
- Confirmatory patching intervenes on many hypothesized components together and checks whether task performance behaves as expected 

3. Patching can target components at diverse levels of granularities. 
- patch the residual stream at a certain layer and position
- output of a certain MLP [layer, position] or Attention Head [layer, head, position]. 
- patch individual neurons or sparse autoencoder features
path patching between two components. Path patching confines each intervention to one target component, isolating a path between components

4. So what's the rule of thumb for patching granularity? Start with coarse patching; reserve patch patching technique for the final step to test which components interact with each other. 
- & choose small (narrow) variations for exploratory patching to narrow down what each component is tracking

5. Corrupted-prompt-based activation patching techniques can take two forms of denoising and noising; denoising restores clean behavior from a corrupted run & noising vise versa. 
- denoising: patch activations from a clean first prompt into a corrupted second prompt “clean → corrupt”. (patching which activations were sufficient to restore the clean prompt behavior) 
- noising: patch activations from a corrupted first prompt into a clean second prompt “corrupt → clean” (patching which activations were necessary to maintain the clear prompt behavior) 
- The right choice depends on the circuit’s logic. 
    - e.g. In an AND circuit, C = A AND B: denoising A or B alone has no effect (the other one is left at the incorrect baseline still after denoising) so noising works better. 
    - e.g. In an OR circuit, C = A OR B: noising A or B alone has no effect (the other one is left at the correct baseline still after noising) so denoising works better. 
- Example of choosing corrupted prompts - Indirect Object Identification demo sentence: “John and Mary went to the store. John gave a bottle of milk to”
    - ![Activation Patching 2](/assets/img/3.png)


6. Metric choice is important and this paper trusts logit difference (= what extent the model knows the correct answer) the most because it is a natural unit for transformers. 
- ![Activation Patching 3](/assets/img/4.png)
- “honorable mention” to KL divergence: compare the full model output not on a specific task 
- Important to track is whether the metric is discrete vs continuous, and whether it’s exponential vs linear; continuous, linear metrics are usually more accurate
