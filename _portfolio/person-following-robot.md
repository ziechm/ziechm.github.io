---
title: "Person-following mobile robot"
excerpt: "My master's thesis on tracking a person and navigating around others in shared indoor spaces.<br/><img src='/images/thesis_title_blur.png' alt='Thesis project preview' style='width:100%;max-width:500px;height:auto;'>"
collection: portfolio
---

<video style="width: 100%; height: auto;" autoplay loop muted playsinline preload="metadata">
  <source src="{{ '/videos/demo2_third_kdenlive_blurred-compressed.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>

For my master's thesis, I developed and evaluated a person-following framework for a mobile robot. The challenge was to keep track of the intended person when people crossed paths or temporarily disappeared from view, while moving around other pedestrians.

## What I worked on

- Improved person tracking through probabilistic data association and camera and LiDAR fusion.
- Connected information about the intended person and tracking uncertainty to the robot's navigation.
- Integrated my work with an existing robot system and evaluated it with recorded data and controlled indoor trials.

## What I learned

I learned how strongly perception and navigation depend on each other. A tracking result is only useful when the robot can act on it, and real-world tests can reveal problems that are easy to miss in isolated experiments. Comparing my work with earlier approaches also helped me understand where an improvement is meaningful and where more testing is needed.

## Where it stands

In the controlled trials, the robot followed the intended person and adjusted its route around other pedestrians while keeping that person in view. These results show what the integrated approach can do in the tested scenarios, but do not establish how it would perform in large crowds.