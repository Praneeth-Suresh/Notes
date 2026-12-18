I have spent the last week exploring problems in the field of robotics. I want to spend some time going over the major gaps that are interesting to investigate in the field. As always, these are the major references of works that I build my ideas upon in this article:

_Heng, Alvin, and Harold Soh. "Know When to Abstain: Optimal Selective Classification with Likelihood Ratios." International Conference on Learning Representations, 2026._

_Ren, Allen Z., et al. "Diffusion Policy Policy Optimization." arXiv preprint arXiv:2409.00588 (2024)._

_Liu, Shuo, et al. "VLS: Steering Pretrained Robot Policies via Vision-Language Models." arXiv preprint arXiv:2602.03973 (2026)._

_Høeg, Sigmund Hennum, et al. "Hybrid Diffusion for Simultaneous Symbolic and Continuous Planning." arXiv preprint arXiv:2509.21983 (2025)._

## Selective Classification

Selective classification is about only predicting when the model is confident with the prediction. This is an important problem because when a model faces a situation that it cannot deal with effectively, ideally it should stop and avoid producing any more dangerous actions.

Powerful AI systems today have a bias to make a prediction at all costs. This is inherited from the design of systems such as large language models, which do not actively work towards declaring a task too difficult. This might not be so big of a problem in language, but it is a significant safety concern that must be addressed when AI goes physical.

However, engineering selective classification has its own challenges because it poses the question of what the robot needs to do when it decides the task is impossible. Should it hand over directly to a human or should it pause? There are some situations where pausing abruptly is dangerous, such as when the policy is controlling a self-driving car.

## Test-time adaptation

Another objective that we would like to achieve with robot policy is the ability to understand its environment and improve accordingly during deployment. This is important because training cannot cover all possible scenarios a robot might encounter in its lifetime. Further, there might be distribution shifts that the robot might need to handle in the environment where it is deployed. A simple example is a robot that is designed to carry cups under a certain mass. It would need its policy to be adjusted if it is deployed in an environment where all cups are slightly heavier.

However, just changing the policy during test time is a very difficult task. This is because when there is a change made to the policy, the underlying behavior needs to be preserved so that the robot can still perform all of its other tasks with the same proficiency. Hence, either some system needs to add on to a fixed pre-trained policy or we need to design a new learning structure with an efficient way to add on knowledge at test time.

## Multi-level Planning

To make robots truly independent, we need the ability for a system to perform planning at multiple levels. Right now, a lot of research focuses on planning to do low-level or simple tasks such as manipulating an object or navigating from one place to another, but often these are composed with each other in long sequences. It is important to make sure that errors are propagated appropriately so that the robot is able to stick to the initial goal it had in mind.

Approaches may attempt to separate out a given number of planners, but I believe that stable long-term planning requires an inbuilt structure that can automatically determine the various levels of plans and persist them to memory in an appropriate manner. This is still a task that presents potential for a lot more investigation.

---

None of these are anywhere near close enough to be topics that can be directly used for research. There’s a lot more narrowing down that needs to be done and what I wanted to do with this article was just to provide a broad overview of what I find interesting in the field. I hope it does inspire you to look at some of these problems and how they might be resolved.
