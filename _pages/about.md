---
layout: about
title: about
permalink: /
subtitle: <em>What I cannot create, I do not understand</em> -- Richard Feynman 

profile:
  align: center
  image: profile_pic.jpg
  image_circular: true # crops the image to make it circular
#  more_info: >
#    <p>555 your office number</p>
#    <p>123 your address street</p>
#    <p>Your City, State 12345</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a Research Scientist at the [Allen Institute of AI](https://allenai.org), working with [Dieter Fox](https://homes.cs.washington.edu/~fox/) on robot learning. 
I'm interested in how robot models can generalize beyond their training data in an efficient and scalable way. I'm also broadly interested in intelligence, how it emerges, and the brain, as I think it has a lot yet to teach us about how embodied intelligence works.  

I received my PhD from the University of Southern California, where I was advised by prof. [Gaurav Sukhatme](https://viterbi.usc.edu/directory/faculty/Sukhatme/Gaurav) in the [RESL](https://uscresl.org) lab. During my PhD, I broadly worked on reinforcement learning, including exploration for RL and zero-shot visual generalization for vision-based RL, and generative diffusion models for controlling robots. 
I've had the privilege of working with the Autonomous Vehicles team at NVIDIA as a research scientist intern in 2022 and 2023 
on Reinforcement Learning for autonomous driving and Diffusion models for scenario generation. 
Before that, I was an intern at the National Institute of Standards and Technology (NIST), where I worked on Generative Adversarial Networks (GANs).

### Research Interests
I mainly work different aspects of robot manipulation, including action, perception, reasoning, and how these pieces interact. These are some of the research questions I'm currently interested in: 

- Factorized, modular, and object centric visual representations. How can these representations emerge naturally from the training data, architecture, and learning objective? how can we use these representations to extrapolate beyond the model's training data? 

- World models: what aspects of world modeling are we missing, that would enable them to perform extrapolative reasoning and inference the way an LLM can? (Hint, I don't think it's as simple as "just learn `p(s'|s,a)`"!). Topics include learning the right state abstractions, which ties nicely with the first bullet point, cognitive maps, and factorizing visual information from dynamics. 

- Compressibility driven exploration for world models. The ability to compress the patterns and symmetries of the world into reusbale abstractions is deeply tied to intelligence. Given an RL agent and a world model, can we use compressibility as a reward signal to enable robots to autonomously curate its own training data, improve its model of the world, and unlock new skills? 