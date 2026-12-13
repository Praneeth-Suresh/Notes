Last winter I spent my time writing about interpretable AI, which was the field I was working on at the time. I found that this was a very productive exercise that helped me communicate some of the key ideas within the field.

This year I'm looking at robotics and I thought that it might be useful to continue this exercise so that you readers can get a picture of what some of the big ideas in the field of robotics are (and hopefully get interested in robotics too).

As always, here is the list of papers that this is based on:

_Chi, Cheng, et al. "Diffusion Policy: Visuomotor Policy Learning via Action Diffusion." arXiv preprint arXiv:2303.04137 (2023)._

_Zhao, Tony Z., et al. "Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware." arXiv preprint arXiv:2304.13705 (2023)._

_Black, Kevin, et al. "π₀: A Vision-Language-Action Flow Model for General Robot Control." arXiv preprint arXiv:2410.24164 (2024)._

_Wagenmaker, Andrew, et al. "Steering Your Diffusion Policy with Latent Space Reinforcement Learning." arXiv preprint arXiv:2506.15799 (2025)._

_Luo, Jianlan, et al. "SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning." arXiv preprint arXiv:2401.16013 (2024)._
## Modern Robotics

Let's dive straight into modern robotics. The goal of the field is to come up with a robot policy that instructs the robot to take a particular action at a particular time, depending on what it needs to achieve and what is around it. In more formal lingo, the robot policy is a conditional probability distribution over the space of actions given a particular observation and a task. Modern robotics tries to develop systems that allow this conditional probability distribution to be learned based on some form of training.

What follows is a range of methods that all try to achieve this one thing, but there is a surprisingly huge diversity of approaches that people have tried, including various learning models and various hacks to make these learning models work well.

## Break it down?

So, there's a lot to get through in that case. However, when it comes to robotics, I do not see a very clean classification of different techniques into different baskets. I'm someone who likes to break down what I study into various segments, but unfortunately the field of modern robot policy has not yielded to my struggles in this regard.

For example, you could try to separate it out by considering different learning models such as diffusion policies, vision-language-action models, or model-based approaches, but this doesn't take into account the fact that there is a lot of overlap between these techniques.

Maybe you could separate out methods based on how they adapt to the external world, but small variants of similar techniques manage to fall into different categories. For example, a diffusion model performs a form of reactive adaptation, but if you add a world model to improve action selection, it becomes a model-based adaptation approach.

So, I find the most suitable way to break down the field is to classify approaches into the different problems they solve. This lends itself well to understanding practical deployment, where it is important to understand which techniques perform the best at which tasks so that you can choose the right technique for the moment. Hence, I am going to structure this post in exactly this way. I'm going to go over the different problems that modern robotics tries to solve and outline a rough picture of what solutions exist to those problems. Let's jump right in!

## General Purpose

There is an understandable desire to make a particular policy work across different tasks. This is so that we can deploy one system that can perform a lot of tasks. Think of a robot that can clean the dishes, rearrange your shelves, as well as mop the floor. To be able to understand human intention and perform all these different tasks requires a vast amount of knowledge and understanding. Usually, the approach used to handle such a scenario is to train a transformer scaled on both many observations of the task being performed as well as Internet-scale data.

Here, what is important is an architecture that can scale up well, and all of us have seen that transformers do just that (which is why they are ubiquitous in LLMs). Thus, transformers have been put together into vision-language-action models that provide an end-to-end pipeline from the language input and the robot observing the scene to the robot performing an action to achieve the task. A lot of the powerful modern approaches to robotics are based on this technique.

## Generalize well

Even if a model can do a lot of tasks, we need to make sure that it is able to operate in a range of different environments. It has been shown that reinforcement learning helps with this. The gains from improving robot performance on a particular task allow it to generally perform better in other tasks as well. This is not a universal result, but it has often been empirically observed.

However, it turns out that reinforcement learning depends on a range of limiting assumptions. One of them is the Markovian assumption. This often breaks down (consider a case where a robot is stationary because it is waiting for an obstacle to clear). Hence, a range of workarounds is needed.

Another generalization technique is to have pre-trained encoders that help a robot understand its environment and the task that it's supposed to perform. This encoder is trained separately from the action module. This heterogeneous training has been empirically observed to allow generalization to broad problem-solving.

## Adapt to the unexpected

The above two problems have a myriad of solutions and we have robots that perform really well on a range of tasks. But this does not automatically mean that robots can be deployed to use cases we are interested in. A lot of the current literature focuses on addressing the elephant in the room of how to make sure the robot adapts to the unexpected in a reasonable manner.

Various techniques relating to the idea of steering come into the picture here. Steering of diffusion policies, which happens during the denoising process, is one well-studied problem. Steering has slowly been generalized to apply to more types of robotics models, such as VLAs.

There is also model-based adaptiveness, where a world model estimates the environmental changes that take place and accordingly adjusts the policy based on this knowledge.

This problem is also important when it comes to safety. A robot can only be safe if the robot does not respond to an observation that is out of distribution with out-of-distribution dangerous actions. Hence the study of adaptation also includes the study of constraints to make sure that the robot can handle unexpected situations in safe ways. Solutions range from control barrier functions to inference-time guidance.

There are a lot of questions that remain unanswered, such as how to get the right balance of performance and safety or how to perform tasks requiring a lot of dexterity with little training. This is what drew me to the field of robotics because there's still a lot of work that needs to be done to get these systems out there. Although most of the foundation is laid, a system needs to bring all of this together in a cohesive and elegant way to get a suitable deployable system.
