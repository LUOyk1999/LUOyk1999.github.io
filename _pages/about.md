---
layout: about
title: About
permalink: /
subtitle: Assistant Professor (PhD Advisor) at Nanjing University

profile:
  align: right
  image: luoyuankai.jpg
  image_circular: false # crops the image to make it circular

news: true  # includes a list of news items
# latest_posts: true  # includes a list of the newest posts
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true  # includes social icons at the bottom of the page
# services: >
#       <p>555 your office number</p>
#       <p>123 your address street</p>
#       <p>Your City, State 12345</p>

---
[[Google Scholar](https://scholar.google.com/citations?user=33f_QqAAAAAJ&hl=en)] [[Github](https://github.com/LUOyk1999)] [Email: yuankailuo@nju.edu.cn] 
<!-- [[OpenReview](https://openreview.net/profile?id=~Yuankai_Luo2)]  -->
<!-- [[CV](https://luoyk1999.github.io/assets/pdf/CV_Yuankai.pdf)] -->

I am currently an Assistant Professor at the [School of Artificial Intelligence](https://ai.nju.edu.cn/), Nanjing University (NJU). I received my PhD degree from the School of Computer Science and Engineering at Beihang University, where I was supervised by [Prof. Lei Shi](https://leishidata.com/) and jointly trained at The Hong Kong Polytechnic University under the supervision of [Prof. Xiao-Ming Wu](https://www4.comp.polyu.edu.hk/~csxmwu/). Before that, I did research supervised by [Veronika Thost](https://scholar.google.com/citations?user=TyScgJ0AAAAJ/).

My research asks a central question: **how can we make models for complex structured data simpler, more efficient, and more reliable?** Driven by the philosophy of "Simplicity," my work has evolved from efficient structural representation and architecture optimization toward real-world embodied intelligence, where lightweight deployment is essential.

**1. Lightweight Architectures for Embodied Intelligence**

- **Lightweight vision-language-action models.** In **SimVLA**, we pair a vision-language backbone with a small action head to isolate what drives manipulation performance. Data shuffling, action normalization, and learning rate had some of the largest effects in our ablations [[NeurIPS 2026](https://openreview.net/forum?id=VMuUVQecnd)]. **[SimVLA 2.0](https://github.com/LUOyk1999/SimVLA2/blob/main/SimVLA_2.pdf)** learns instruction embeddings directly from robot demonstrations for recurring tasks, without language pretraining. **CORAL** scales to multiple tasks by routing each instruction to a lightweight LoRA expert [[IROS 2026](https://arxiv.org/abs/2603.09298)].

- **Agent architectures for embodied intelligence.** We study how agents turn language instructions into closed-loop control by combining high-level planning with reusable sensing and control skills. In aerial navigation, for example, an agent can call a tool to estimate distance, command a maneuver, and use the measured outcome to decide what to do next.

- **Visual understanding for embodied agents.** We study how lightweight agents can interpret their surroundings and identify what matters for a given task. One study examines whether a model can locate an object described in language and interpret an event involving that object in an aerial image.


**2. Efficient Structural Representation and Architecture Optimization**

- **Systematic Architecture Refinement (ModernGNN / GNN+)**: revisited classic GNNs through a systematic integration of message passing, residual connections, normalization, and regularization, establishing strong and simple baselines for node- and graph-level learning [[NeurIPS 2024](https://openreview.net/forum?id=xkljKdGe4E), [ICML 2025](https://arxiv.org/abs/2502.09263), [ICLR 2025](https://openreview.net/forum?id=PwxYoMvmvy)].

- **Structural Encoding and Graph Transformers**: developed compact, discrete, and interpretable **Node IDs** through vector quantization [[ICLR 2025]](https://openreview.net/forum?id=t9lS1lX9FQ), and designed Graph Transformers for complex topologies, including DAGs [[NeurIPS 2023]](https://openreview.net/forum?id=g49s1N5nmO) and multi-level structures [[NeurIPS 2024]](https://openreview.net/forum?id=U4KldRgoph). These methods have been applied to molecular property prediction [[NeurIPS 2023]](https://openreview.net/forum?id=wEiUGpcr0M) and scholarly impact profiling [[KDD 2023]](https://dl.acm.org/doi/abs/10.1145/3580305.3599845).

- **Graph Generation**: proposed **SimGFM**, a simplified discrete flow matching framework that uses endpoint-focused scheduling and safe projection to reduce graph generation from hundreds of sampling steps to fewer than ten [[ICML 2026](https://openreview.net/forum?id=Z3xgDd5B2L)].
