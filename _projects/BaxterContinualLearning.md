---
layout: research-project
title: "Teaching an Old Dog New Tricks"
subtitle: "Continual Kinesthetic Teaching with Baxter"
description: "A ROS 2 learning pipeline connecting kinesthetic demonstrations, visual inpainting, diffusion-policy inference, and continual learning."
tags: ["ROS 2", "Diffusion Policies", "Continual Learning"]
date: 2026-12-02
featured: true
preview_gif: "/assets/images/projects/bringbackbaxter/continual-card.mp4?v=2"
published: true
permalink: /projects/baxter-continual-learning/
code: "https://github.com/RethoughtRobotics/RethoughtAI"
models: "https://huggingface.co/models?author=andnetdeboer&search=multitaskdit_BlueCupRedKin100_inpainted_v2_wsd1e4lin"
data: "https://huggingface.co/datasets?author=andnetdeboer&search=measured_lead6"
---

<div style="max-inline-size: 800px; margin: 0 auto 2rem;">
  <video src="/assets/images/projects/bringbackbaxter/overview-web.mp4" poster="/assets/images/projects/bringbackbaxter/overview-web-poster.jpg" style="width: 100%; height: auto; display: block; border-radius: 0; margin: 0;" autoplay loop muted playsinline controls aria-label="Project overview: kinesthetic demonstrations, live inpainting, autonomous rollouts, corrections during rollouts, and new tasks on Baxter."></video>
</div>

## Overview

My final project in Northwestern's MS in Robotics program asks how a robot policy can keep improving from human corrections without forgetting what it already learned.

### Why Baxter?

I chose Baxter because its series elastic actuators make it naturally compliant and ideal for kinesthetic teaching. Since Rethink closed its doors, nearly a decade of progress in robot learning has followed, and I wanted to see what happens when you bring that progress to hardware many have written off. I replaced Baxter's original record-and-replay teaching and hard-coded object detection with end-to-end imitation learning: human demonstrations train a diffusion policy that maps camera images to actions, and between rounds a person can step in to correct failures kinesthetically. Each round of corrections is folded back into the policy without retraining from scratch, blending recent corrections with prior data to balance stability and plasticity<sup class="cite">[<a href="#ref-1">1</a>]</sup>.

## Methods

The system has four parts, shown below. A person teaches Baxter by guiding its arms, a live inpainting node removes that person from the camera images, a diffusion policy acts on the clean images, and an update loop folds each round of corrections back into the policy without retraining from scratch.

<figure style="max-width:900px;margin:2rem auto;"><img src="/assets/images/projects/bringbackbaxter/figures/system.svg?v=34" alt="Two loops share one robot. The live loop runs at every step: Baxter's camera images, with the person inpainted out, go to the policy, whose actions drive Baxter. The update loop runs between rounds: corrections made by hand are inpainted the same way, then train an update with replay that produces the next policy." style="width:100%;height:auto;display:block;border:none;box-shadow:none;margin:0;"></figure>

### Kinesthetic Teaching

Squeezing the wrist cuff switches that arm to gravity compensation mode, so a person can guide it freely by hand. Each demonstration logs the camera streams and joint states to a ROS 2 bag (MCAP), which is then exported to a LeRobot dataset for training.

<div style="max-width: 640px; margin: 2rem auto;">
  <video src="/assets/images/projects/bringbackbaxter/inpainting-swipe.mp4" poster="/assets/images/projects/bringbackbaxter/inpainting-swipe.jpg" style="width: 100%; height: auto; display: block;border-radius:0;" autoplay loop muted playsinline aria-label="A demonstration from the overhead camera: left of the moving line the recording, right of it the demonstrator removed by inpainting."></video>
</div>

#### Action Labels

Typically in a teleoperated demonstration, the teleop commands to the robot controller are recorded as the action label. At inference the policy outputs this same command, enabling the policy to be decoupled from the controller's lag. During a kinesthetic demonstration the robot is driven by the operator directly. The robot records only the measured tool center point (TCP) pose $x_t$ at each step $t$; however, at inference the policy is required to drive the robot controller, so a label must be recovered that lets the controller reproduce the demonstration. I use a simple proportional controller $u = K(x^d - x)$ to track the desired pose $x^d$, which it follows approximately $1/K$ seconds behind:

$$
\frac{X(s)}{X^d(s)} = \frac{K}{s+K}.
$$

So the label for step $t$ is the pose $L$ steps later, where $L$ is the controller's lag in steps. The shift is applied once, at export, so at inference the policy itself predicts poses $L$ steps ahead. The diffusion policy $\pi_\theta(A_t \mid o_t)$<sup class="cite">[<a href="#ref-2">2</a>]</sup> maps camera images and joint angles $o_t$ to a chunk $A_t$ of the next $H$ labels, each with a gripper state $g$:

$$
a_t = x_{t+L}, \qquad A_t = \big[(a_{t+1}, g_{t+1}),\ \dots,\ (a_{t+H}, g_{t+H})\big].
$$

On Baxter, $K = 6\ \mathrm{s^{-1}}$, tuned on the robot. With the joints' own delay the lag is about 0.24 s, so $L = 6$ at 25&nbsp;Hz. Each chunk holds $H = 32$ labels; Baxter executes 20, then inpaints the next chunk from the last action.

### Live Inpainting

<style>.steps3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1rem 1.5rem;margin:1.25rem 0 1.75rem;max-width:100%;}.steps3>div{position:relative;min-width:0;}.steps3>div+div::before{content:"";position:absolute;left:-0.75rem;top:0;bottom:0;border-left:1px solid #d9d9d9;}@media (max-width:640px){.steps3{grid-template-columns:1fr;}.steps3>div+div::before{display:none;}}</style>
<div class="steps3">
<div>
<img src="/assets/images/projects/bringbackbaxter/figures/inpaint_step1.jpg" alt="The third-eye camera frame: a person's hand holds Baxter's wrist cuff, their torso is visible behind the table." style="width:100%;height:auto;display:block;margin:0;border:none;box-shadow:none;">
<p style="margin:0.4rem 0 0;font-size:0.85rem;line-height:1.4;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;"><b>Original</b> Hand on the wrist cuff</p>
</div>
<div>
<img src="/assets/images/projects/bringbackbaxter/figures/inpaint_step2.jpg" alt="The same frame with every person pixel painted pink." style="width:100%;height:auto;display:block;margin:0;border:none;box-shadow:none;">
<p style="margin:0.4rem 0 0;font-size:0.85rem;line-height:1.4;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;"><b>Mask</b> SAM3<sup class="cite">[<a href="#ref-3">3</a>]</sup> prompt: "person"</p>
</div>
<div>
<img src="/assets/images/projects/bringbackbaxter/figures/inpaint_step3.jpg" alt="The same frame after LaMa: the hand, arm and torso are gone and the cuff edge is filled in." style="width:100%;height:auto;display:block;margin:0;border:none;box-shadow:none;">
<p style="margin:0.4rem 0 0;font-size:0.85rem;line-height:1.4;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;"><b>Inpaint</b> LaMa<sup class="cite">[<a href="#ref-4">4</a>]</sup> fills only the mask</p>
</div>
</div>

Teaching by hand puts a person in every camera frame. This is a major problem because the hand moving the arm also predicts the action. The policy can learn to follow the hand instead of the task, known as *causal confusion*<sup class="cite">[<a href="#ref-5">5</a>]</sup>, and at run time there is no hand to follow. Previous work removes the person after recording. DexForce<sup class="cite">[<a href="#ref-6">6</a>]</sup>, for example, replays each demonstration without the person and records the cameras again, and KineDex<sup class="cite">[<a href="#ref-7">7</a>]</sup> masks the person with Grounded-SAM and fills the region offline with ProPainter<sup class="cite">[<a href="#ref-8">8</a>]</sup>, which is too slow to use live.

For this project, however, I wanted to correct the robot quickly and could not afford an extra offline inpainting step. So I built [ros2_inpaint](https://github.com/RethoughtRobotics/ros2_inpaint), a ROS 2 node that masks the person with SAM3<sup class="cite">[<a href="#ref-3">3</a>]</sup> and fills the mask with LaMa<sup class="cite">[<a href="#ref-4">4</a>]</sup> as frames arrive, both at inference and while recording demonstrations and corrections. No image post-processing is needed between rounds.

<div style="display: flex; flex-wrap: wrap; gap: 1.5rem; align-items: center; justify-content: center; margin: 1.5rem auto;">
<div style="flex: 1 1 480px; min-width: 0;">
<img src="/assets/images/projects/bringbackbaxter/ros2_inpaint/overview.svg?v=2" alt="How ros2_inpaint works: the camera frame goes to SAM3, which outputs a mask; LaMa fills the mask; the fill is added to the original frame" style="width:100%;height:auto;display:block;margin:0;border:none;box-shadow:none;">
</div>
<div style="flex: 0 1 240px; align-self: stretch; display: flex; flex-direction: column; justify-content: center; text-align: center; border-left: 1px solid #bbb; padding: 0 0 0 1.5rem;">
  <a href="https://github.com/RethoughtRobotics/ros2_inpaint" target="_blank" style="text-decoration: none; color: #24292f;">
    <img src="/assets/images/projects/bringbackbaxter/ros2_inpaint/title.svg" alt="ROS 2 Inpaint" style="max-width: 220px; width: 100%; display: block; margin: 0 auto; border: none; box-shadow: none;">
    <span style="display: inline-flex; align-items: center; gap: 0.4rem; margin-top: 0.75rem; font-size: 0.9rem;">
      <svg height="16" width="16" viewBox="0 0 16 16" style="fill: #24292f;"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>
      RethoughtRobotics/ros2_inpaint
    </span>
  </a>
</div>
</div>

#### Choosing the Inpainter

I compared fill methods offline on the demonstration videos: OpenCV's Telea fill<sup class="cite">[<a href="#ref-9">9</a>]</sup>, which only extends the colours at the mask edge; two video diffusion inpainters, MiniMax-Remover<sup class="cite">[<a href="#ref-10">10</a>]</sup> and EffectErase<sup class="cite">[<a href="#ref-11">11</a>]</sup>, which fill 81-frame clips at once; and LaMa<sup class="cite">[<a href="#ref-4">4</a>]</sup>, a single-image network. The diffusion models run at ~2 to 3 Hz, far below the camera rate, while LaMa fills a frame in ~17 ms (~58 Hz) on the same GPU, so the live node uses LaMa.

<div style="display:flex;flex-wrap:wrap;gap:1.25rem;align-items:center;justify-content:space-between;margin:1.5rem 0 2rem;">
<div style="flex:1 1 360px;min-width:0;">
<table style="width:100%;border-collapse:collapse;border-left:none;border-right:none;background:none;margin:0 auto;font-size:0.95rem;line-height:1.4;border:1px solid #000;"><thead style="border-bottom:1px solid #000;background:none;"><tr><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;">Method</th><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;">Fill</th><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;">Speed</th></tr></thead><tbody><tr><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;font-weight:normal;"><a href="https://docs.opencv.org/4.x/d7/d8b/group__photo__inpaint.html">Telea</a><sup class="cite">[<a href="#ref-9">9</a>]</sup></th><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">edge fill</td><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">8 Hz</td></tr><tr><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;font-weight:normal;"><a href="https://github.com/zibojia/MiniMax-Remover">MiniMax-Remover</a><sup class="cite">[<a href="#ref-10">10</a>]</sup></th><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">video diffusion</td><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">2.9 Hz</td></tr><tr><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;font-weight:normal;"><a href="https://github.com/FudanCVL/EffectErase">EffectErase</a><sup class="cite">[<a href="#ref-11">11</a>]</sup></th><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">video diffusion</td><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">2.4 Hz</td></tr><tr><th style="padding:0.4rem 0.7rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;font-weight:normal;"><a href="https://github.com/advimman/lama">LaMa</a><sup class="cite">[<a href="#ref-4">4</a>]</sup></th><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">image network</td><td style="padding:0.4rem 0.7rem;border:1px solid #000;background:none;white-space:nowrap;">58 Hz</td></tr></tbody></table>
</div>
<div style="flex:1 1 340px;max-width:400px;">
<img src="/assets/images/projects/bringbackbaxter/figures/inpaint_compare.jpg?v=2" alt="Three frames from a demonstration, each shown as the source, the person mask, and the Telea, MiniMax-Remover and LaMa fills." style="width:100%;height:auto;display:block;margin:0;border:none;box-shadow:none;">
</div>
</div>

<!-- TODO: result: which inpainter the policy trains best on (MiniMax and EffectErase models exist for SweepTrash). -->

#### Optimizing for Speed

In this pipeline, segmentation was the bottleneck. When I naively ran SAM3 on every frame, the node processed frames at 5.2 Hz, with images arriving 270 to 400 ms late. To improve speed, I moved SAM3 to its own process, so it did not compete with the LaMa fill for Python's interpreter lock. I then compiled its network with <code>torch.compile</code> and reused the encoding of the text prompt, since the prompt was not changed mid-task. Together these brought SAM3 to about 15 masks per second on one RTX 6000 Ada, using 4&nbsp;GB of&nbsp;its&nbsp;memory.

<style>
sup.cite { font-size: 0.72em; line-height: 0; vertical-align: super; }
</style>

<table style="width:100%;border-collapse:collapse;background:none;margin:1.5rem auto;font-size:0.88rem;line-height:1.3;border:1px solid #000;"><thead style="background:none;"><tr><th style="padding:0.25rem 0.6rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;"></th><th style="padding:0.25rem 0.6rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;">SAM3 masks</th><th style="padding:0.25rem 0.6rem;text-align:left;font-weight:bold;border:1px solid #000;background:none;white-space:nowrap;">Inpainted output</th></tr></thead><tbody><tr><td style="padding:0.25rem 0.6rem;border:1px solid #000;background:none;white-space:nowrap;">Naive</td><td style="padding:0.25rem 0.6rem;border:1px solid #000;background:none;white-space:nowrap;">5.2 Hz</td><td style="padding:0.25rem 0.6rem;border:1px solid #000;background:none;white-space:nowrap;">5.2 Hz</td></tr><tr><td style="padding:0.25rem 0.6rem;border:1px solid #000;background:none;white-space:nowrap;">Optimized</td><td style="padding:0.25rem 0.6rem;border:1px solid #000;background:none;white-space:nowrap;">15 Hz</td><td style="padding:0.25rem 0.6rem;border:1px solid #000;background:none;white-space:nowrap;">30 Hz</td></tr></tbody></table>

The camera runs at 30 Hz, twice as fast as SAM3, which runs asynchronously on the newest frame, and the frames between wait in a queue for the next mask. Optical flow<sup class="cite">[<a href="#ref-12">12</a>]</sup> moves the masks on either side onto each queued frame, and their union becomes its mask, so nothing that enters the frame between masks goes unmasked.

<img src="/assets/images/projects/bringbackbaxter/ros2_inpaint/node.svg?v=25" alt="ros2_inpaint at run time: camera frames go to optical flow, which moves the latest SAM3 masks onto every frame; SAM3 runs in its own process at 15 Hz; LaMa fills the mask and the frames go to the policy and recorder at 30 Hz." style="width:100%;max-width:680px;height:auto;display:block;margin:1.5rem auto;border:none;box-shadow:none;">

### Policy

For the policy I use LeRobot's Multi-Task Diffusion Transformer, about 216M parameters, of which 153M are trained. Each step it sees the last two frames from the gripper camera and the overhead camera, the arm's joint angles, and a text instruction. A CLIP ViT-B/16 encodes the images (86M parameters, fine-tuned at a tenth of the learning rate so the pretrained features survive), and a frozen CLIP text encoder (63M) embeds the instruction through a small trained projection. Those, plus a sinusoidal embedding of the diffusion timestep, form the conditioning for a 4-layer transformer (hidden size 512, 8 heads, 67M parameters) that denoises a 32-step action chunk in 10 DDPM steps. The robot executes the first 20 actions while the next chunk is planned.

<img src="/assets/images/projects/bringbackbaxter/figures/policy-architecture.png" alt="RGB images, a text instruction, robot joint angles and the diffusion timestep condition a diffusion transformer that denoises a sequence of actions." style="max-width:720px;width:100%;height:auto;display:block;margin:2rem auto 0.5rem;border:none;box-shadow:none;">
<p style="text-align:center;font-size:0.9rem;color:#555;margin:0 auto 2rem;max-width:720px;">Multi-Task Diffusion Transformer policy. Adapted from<sup class="cite">[<a href="#ref-13">13</a>]</sup>.</p>

### Continual Human-Gated DAgger

<div style="display:flex;gap:2rem;align-items:center;flex-wrap:wrap;margin:0 0 1.5rem;"><p style="flex:1 1 320px;margin:0;">Corrections follow HG-DAgger<sup class="cite">[<a href="#ref-14">14</a>]</sup>. When the policy starts to fail during a rollout, the operator can simply squeeze the wrist cuff to take control and move the arm by hand. Releasing the cuff returns control to the policy. Only the frames recorded during the intervention are added to the dataset. Some works keep the policy frozen and train a residual model on top of it<sup class="cite">[<a href="#ref-17">17</a>, <a href="#ref-18">18</a>, <a href="#ref-19">19</a>]</sup>, while others update the whole policy<sup class="cite">[<a href="#ref-15">15</a>, <a href="#ref-16">16</a>]</sup>. In this work, the whole policy is updated. However, unlike traditional HG-DAgger, the model is <em>not retrained from scratch</em>. Instead, it is continually updated with a warmup-stable-decay schedule.</p><div style="flex:0 1 460px;min-width:280px;"><video src="/assets/images/projects/bringbackbaxter/corrections.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/corrections-poster.jpg?v=2" style="width:100%;height:auto;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline aria-label="Cuff corrections on three tasks, stacking crates, sweeping trash and putting a cup in a container. A red border marks the time the person holds the cuff."></video></div></div>

#### Training Schedule

A standard cosine schedule fixes the training length $T$ up front and anneals the learning rate to near zero by step $T$. The finished model is no longer useful for continual training. Teaching it something new means raising the learning rate again or retraining, and raising the rate on a converged model increases its loss on what it already learned<sup class="cite">[<a href="#ref-20">20</a>]</sup>, a form of catastrophic forgetting. So I train with a warmup-stable-decay (WSD) schedule<sup class="cite">[<a href="#ref-21">21</a>]</sup>. The main run holds the learning rate at a constant $\eta$ and never decays. To get a deployable model at step $s$, a decay branch forks off and anneals linearly to zero over $0.1\,s$ steps. Each round resumes from the previous round's stable checkpoint, with its weights, AdamW state and step count, and continues at $\eta$ with the new&nbsp;data&nbsp;mixed&nbsp;in.

<img src="/assets/images/projects/bringbackbaxter/figures/wsd_design_equal.png?v=3" alt="Learning rate over training steps: one warmup, a constant rate, and a decay branched off it for the base model and each update." style="max-width:760px;width:100%;height:auto;display:block;margin:2rem auto;border:none;box-shadow:none;">

#### Replay Mixture

Each round has to learn the corrections without losing what the policy already does. Training mostly on corrections learns them quickly but forgets earlier behavior, and replaying too much old data means the corrections are never learned.

In the brain, new experiences are replayed alongside old ones, which is thought to keep new learning from overwriting old memories<sup class="cite">[<a href="#ref-22">22</a>]</sup>. Continual pretraining of language models keeps a fraction of the old data in every batch for the same reason<sup class="cite">[<a href="#ref-23">23</a>]</sup>. Replay has also been found to reduce forgetting when fine-tuning robot policies on new tasks, though too much of it can hurt adaptation<sup class="cite">[<a href="#ref-24">24</a>]</sup>. I balance every batch by mixing earlier data with the new corrections, and the replay share sets the balance between keeping old behavior and learning the correction.

Let $$\mathcal{D}_{\text{old}}$$ be all earlier data, $$\mathcal{D}_{\text{new}}$$ the new corrections, and $r$ the replay share. Each update minimizes

$$\mathcal{L} = r\,\mathbb{E}_{\mathcal{D}_{\text{old}}}[\ell] + (1-r)\,\mathbb{E}_{\mathcal{D}_{\text{new}}}[\ell].$$

I swept several replay shares in simulation, shown in the experiments below, and use $r = 0.9$, so each batch of $B = 96$ frames holds about 86 replayed frames and 10 correction frames. A round trains until each of its $$N_{\text{new}}$$ correction frames has been seen $P = 10$ times, which takes $S$ steps.

<div style="display:flex;gap:2.5rem;align-items:center;justify-content:center;margin:2rem 0;flex-wrap:wrap;"><div style="flex:0 1 440px;min-width:0;"><div style="font-size:0.9rem;line-height:1.8;margin-bottom:0.75rem;"><div style="font-weight:600;font-size:1.05rem;margin-bottom:0.4rem;">One batch of 96 frames</div><div><span style="display:inline-block;width:0.9em;height:0.9em;background:#c8c8c8;margin-right:0.5em;vertical-align:-0.1em;"></span>Replay, 86 frames</div><div><span style="display:inline-block;width:0.9em;height:0.9em;background:#a51c1c;margin-right:0.5em;vertical-align:-0.1em;"></span>Correction, 10 frames</div><div><span style="display:inline-block;width:0.9em;height:0.9em;background:#8fb4e3;margin-right:0.5em;vertical-align:-0.1em;"></span>Person, removed by inpainting</div></div><img src="/assets/images/projects/bringbackbaxter/figures/training_batch_strip.jpg" alt="One training batch of 96 frames: 90% replayed earlier data, 10% human corrections, with the person masked out by inpainting." style="display:block;width:100%;height:auto;border:none;box-shadow:none;margin:0;"></div><div style="flex:0 1 240px;text-align:center;">\[S = \frac{P\,N_{\text{new}}}{(1-r)\,B}\]<div style="font-size:0.9rem;line-height:1.6;">steps per round</div></div></div>

## Experiments

I swept the replay share in simulation to control the success evaluation across different settings, with ten simulated Baxters running in parallel and 100 rollouts per model. This narrowed the range of replay shares to try on the robot, though from a single task only. Without replay, the policy learned the new area (34%) but lost the original one (0%). Replaying 25% of earlier data kept the original area at 90% and reached 58% in the new one. On the robot, I only compared 90%, 75% and 50% replay informally, over a few rollouts. At 75% and 50%, the policy got worse at what it already did, so 90% replay is used to maintain previously learned skills. The controlled results here come from simulation, and a fair comparison on the real robot, with fixed start layouts for each task, would be the next thing to try.

<!-- Equal heights: each item grows in proportion to its aspect ratio (video 960x640, plot 1300x840). -->
<div style="display:flex;gap:1.5rem;align-items:flex-start;margin:2rem auto;">
  <video src="/assets/images/projects/bringbackbaxter/sim-fleet-crop-trim.mp4" poster="/assets/images/projects/bringbackbaxter/sim-fleet-crop-trim-poster.jpg" style="flex:1.5 1 0;min-width:0;width:100%;height:auto;aspect-ratio:960/640;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline aria-label="Ten simulated Baxter robots picking up a blue cup at the same time."></video>
  <img src="/assets/images/projects/bringbackbaxter/figures/replay.png" alt="Simulation success in the original and new regions against the share of replayed data, with the data mixture below." style="flex:1.548 1 0;min-width:0;width:100%;height:auto;aspect-ratio:1300/840;display:block;border:none;box-shadow:none;margin:0;">
</div>

<div style="display:flex;flex-wrap:wrap;gap:1.5rem;align-items:center;margin:1.5rem 0;">
<div style="flex:1 1 320px;min-width:0;" markdown="1">

On the robot, I first used a deliberately simple task as a benchmark for continual updates, picking up a blue cup and placing it in a red container. The task itself is easy, which keeps the focus on whether each update adds a new skill without losing the old ones. The base policy was trained on 100 demonstrations with the cup on the left of the table. Two update rounds followed, each continuing from the previous model. The first added 20 demonstrations with the cup on the right, and the second added 50 of picking up a fallen cup. Over 20 trials each, success on the left stayed at 17 to 18 out of 20, while the right side rose from 0 to 14 and the fallen cup from 0 to 7.

</div>
<figure style="flex:0 0 auto;margin:0;">
  <img src="/assets/images/projects/bringbackbaxter/figures/setup-regions.png" alt="The robot table split into the region the base demonstrations covered (in distribution) and the new region (OOD)." style="height:260px;width:auto;display:block;margin:0;border:none;box-shadow:none;">
  <figcaption style="margin:0.4rem 0 0;font-size:0.85rem;text-align:center;">Experimental setup</figcaption>
</figure>
</div>

<div style="display:flex;gap:1.25rem;align-items:center;margin:2rem 0;">
<div style="flex:1.25 1 0;min-width:0;display:flex;gap:0.5rem;">
<figure style="flex:1 1 0;min-width:0;margin:0;">
  <figcaption style="margin:0 0 0.4rem;font-size:0.9rem;text-align:center;">Original Area</figcaption>
  <video src="/assets/images/projects/bringbackbaxter/cup/original.mp4" poster="/assets/images/projects/bringbackbaxter/cup/original.jpg" style="width:100%;height:auto;aspect-ratio:588/700;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline preload="metadata" aria-label="Round 2 policy, original area: overhead camera above, gripper camera below."></video>
</figure>
<figure style="flex:1 1 0;min-width:0;margin:0;">
  <figcaption style="margin:0 0 0.4rem;font-size:0.9rem;text-align:center;">New Area</figcaption>
  <video src="/assets/images/projects/bringbackbaxter/cup/new.mp4" poster="/assets/images/projects/bringbackbaxter/cup/new.jpg" style="width:100%;height:auto;aspect-ratio:588/700;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline preload="metadata" aria-label="Round 2 policy, new area: overhead camera above, gripper camera below."></video>
</figure>
<figure style="flex:1 1 0;min-width:0;margin:0;">
  <figcaption style="margin:0 0 0.4rem;font-size:0.9rem;text-align:center;">Fallen Cup</figcaption>
  <video src="/assets/images/projects/bringbackbaxter/cup/fallen.mp4" poster="/assets/images/projects/bringbackbaxter/cup/fallen.jpg" style="width:100%;height:auto;aspect-ratio:588/700;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline preload="metadata" aria-label="Round 2 policy, fallen cup: overhead camera above, gripper camera below."></video>
</figure>
</div>
<div style="flex:1 1 0;min-width:0;"><svg class="cupchart" viewBox="0 0 520 330" role="img" aria-label="Robot success over the base model and two update rounds: original area 90, 85, 90%; new area 0, 70, 70%; fallen cup 0, 0, 35%." style="width:100%;max-width:520px;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><line x1="62" y1="18" x2="62" y2="282" stroke="#000" stroke-width="0.8"/><line x1="62" y1="282" x2="395" y2="282" stroke="#000" stroke-width="0.8"/><line x1="58" y1="282.0" x2="62" y2="282.0" stroke="#000" stroke-width="0.8"/><text x="54" y="286.5" font-size="13" text-anchor="end">0</text><line x1="58" y1="216.0" x2="62" y2="216.0" stroke="#000" stroke-width="0.8"/><text x="54" y="220.5" font-size="13" text-anchor="end">25</text><line x1="58" y1="150.0" x2="62" y2="150.0" stroke="#000" stroke-width="0.8"/><text x="54" y="154.5" font-size="13" text-anchor="end">50</text><line x1="58" y1="84.0" x2="62" y2="84.0" stroke="#000" stroke-width="0.8"/><text x="54" y="88.5" font-size="13" text-anchor="end">75</text><line x1="58" y1="18.0" x2="62" y2="18.0" stroke="#000" stroke-width="0.8"/><text x="54" y="22.5" font-size="13" text-anchor="end">100</text><line x1="82" y1="282" x2="82" y2="286" stroke="#000" stroke-width="0.8"/><text x="82" y="302" font-size="13.5" text-anchor="middle">base</text><line x1="228.5" y1="282" x2="228.5" y2="286" stroke="#000" stroke-width="0.8"/><text x="228.5" y="302" font-size="13.5" text-anchor="middle">round 1</text><line x1="375" y1="282" x2="375" y2="286" stroke="#000" stroke-width="0.8"/><text x="375" y="302" font-size="13.5" text-anchor="middle">round 2</text><text transform="translate(18,150.0) rotate(-90)" font-size="13.5" text-anchor="middle">robot success (%)</text><g class="cs" style="--i:0"><path d="M82.0,44.4 L228.5,57.6 L375.0,44.4" pathLength="1" fill="none" stroke="#1f5fa8" stroke-width="1.8"/><circle class="cm" cx="82.0" cy="44.4" r="4.2" style="--j:0" fill="#fff" stroke="#1f5fa8" stroke-width="1.4"/><circle class="cm" cx="228.5" cy="57.6" r="4.2" style="--j:1" fill="#fff" stroke="#1f5fa8" stroke-width="1.4"/><circle class="cm" cx="375.0" cy="44.4" r="4.2" style="--j:2" fill="#fff" stroke="#1f5fa8" stroke-width="1.4"/><text class="cl" x="387" y="48.9" font-size="13.5" fill="#1f5fa8">original area</text></g><g class="cs" style="--i:1"><path d="M82.0,282.0 L228.5,97.2 L375.0,97.2" pathLength="1" fill="none" stroke="#c0392b" stroke-width="1.8"/><rect class="cm" x="78.4" y="278.4" width="7.2" height="7.2" style="--j:0" fill="#fff" stroke="#c0392b" stroke-width="1.4"/><rect class="cm" x="224.9" y="93.6" width="7.2" height="7.2" style="--j:1" fill="#fff" stroke="#c0392b" stroke-width="1.4"/><rect class="cm" x="371.4" y="93.6" width="7.2" height="7.2" style="--j:2" fill="#fff" stroke="#c0392b" stroke-width="1.4"/><text class="cl" x="387" y="101.7" font-size="13.5" fill="#c0392b">new area</text></g><g class="cs" style="--i:2"><path d="M82.0,282.0 L228.5,282.0 L375.0,189.6" pathLength="1" fill="none" stroke="#000" stroke-width="1.8"/><path class="cm" d="M82.0,277.0 L86.2,282.0 L82.0,287.0 L77.8,282.0 Z" style="--j:0" fill="#fff" stroke="#000" stroke-width="1.4"/><path class="cm" d="M228.5,277.0 L232.7,282.0 L228.5,287.0 L224.3,282.0 Z" style="--j:1" fill="#fff" stroke="#000" stroke-width="1.4"/><path class="cm" d="M375.0,184.6 L379.2,189.6 L375.0,194.6 L370.8,189.6 Z" style="--j:2" fill="#fff" stroke="#000" stroke-width="1.4"/><text class="cl" x="387" y="194.1" font-size="13.5" fill="#000">fallen cup</text></g></svg></div>
</div>

## Results

Continual updates were tested on two more difficult bimanual tasks, stacking crates and sweeping. In each, the policy ran until it failed, the operator corrected it, and the next round trained on those corrections. For stacking, the operator's share of control fell from 65% to 12% over three rounds. For sweeping, one round raised success from 1 to 6 out of 10, and a second took a new brush and dustpan from 1 to 7 while keeping the original.

### Stacking Crates
{: style="border-bottom:1px solid #d0d0d0;padding-bottom:0.6rem;"}

<style>.textvid{display:flex;flex-wrap:wrap;gap:2.5rem;align-items:center;margin:0;}.textvid>.tv-text{flex:1 1 300px;min-width:0;}.textvid>.tv-text>p:last-child{margin-bottom:0;}.textvid>.tv-col{flex:1 1 420px;max-width:480px;min-width:0;display:flex;justify-content:center;padding-left:1.5rem;box-sizing:border-box;}.tv-vid{flex:0 0 auto;width:75%;aspect-ratio:330/176;position:relative;}.tv-vid>video{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;margin:0;}</style>
<div class="textvid">
<div class="tv-text" markdown="1">

Baxter stacks two crates bimanually. Grasping one rigid crate with both grippers closes a kinematic chain, so relative pose error between the arms creates internal forces, which Baxter's series elastic actuators absorb compliantly. Each placement then requires precise alignment for a peg-in-slot insertion.

</div>
<div class="tv-col"><div class="tv-vid"><video src="/assets/images/projects/bringbackbaxter/crate_closeup.mp4?v=4" poster="/assets/images/projects/bringbackbaxter/crate_closeup.jpg?v=4" autoplay loop muted playsinline preload="metadata" aria-label="Side view of Baxter lowering a crate onto the stack so its pegs line up."></video></div></div>
</div>

<!-- TODO: Pepsi box clip, demos/corrections used, success rate. -->

<div style="margin:0.75rem 0 0.25rem;font-size:1.1rem;font-weight:600;color:#111;">Corrections</div>

<div style="display:flex;flex-wrap:wrap;gap:2.5rem;align-items:flex-start;margin:0 0 2rem;">
<div style="flex:1 1 300px;min-width:0;" markdown="1">

In this round 2 episode, the policy starts on its own, the operator takes over early for about seven seconds, and the policy finishes the rest. This is repeated across multiple rounds.

<div class="ix-player" id="crate-player" data-default="2/1"><video muted playsinline loop preload="metadata" poster="/assets/images/projects/bringbackbaxter/crate-player-poster.jpg" aria-label="Overhead camera of the selected crate episode."></video><span class="ix-player-tag">policy</span></div>
<div class="ix-player-bar"><span class="ix-player-cap">Round 2<span class="ix-sep"></span>Episode 1</span><button type="button" class="ix-step ix-prev" aria-label="Previous episode"></button><button type="button" class="ix-step ix-next" aria-label="Next episode"></button><button type="button" class="ix-speed" data-rate="1" aria-pressed="false" aria-label="Real speed">1&times;</button><button type="button" class="ix-speed" data-rate="2" aria-pressed="true" aria-label="Twice real speed">2&times;</button></div>

Round 1 had 20 corrected episodes and each later round had 10, each trained on the corrections from the round before. The operator's share of control fell from 65% in round 1 to 12% in round 3 and stayed there in round 4. Interventions also moved later in the task. The policy completed about one of the eight steps on its own in round 1, and about six by round 4.

The timeline shows who controlled the arms at each moment of every episode, grey for the policy and red for the operator. It measures control, not task success. Click a row to play that episode from that point.

</div>
<div style="flex:1 1 420px;max-width:480px;min-width:0;">
{% include intervention-explorer.html show="10" player="crate-player" data="movecrate_interventions" videos="/assets/images/projects/bringbackbaxter/movecrate/" fallback="/assets/images/projects/bringbackbaxter/figures/intervention_timeline_per_episode.png" %}
</div>
</div>

<div style="margin:2.5rem 0 1rem;padding-top:0.6rem;border-top:1px solid #d0d0d0;font-size:1.1rem;font-weight:600;color:#111;">Rollout</div>

In this round 4 run the policy moves the crate on its own: both arms lift it together, line it up over the other stack and set it down. The overhead camera is on the left and the two wrist cameras on the right, and the inset shows the top crate going down.

<div style="display:flex;flex-wrap:wrap;gap:1.5rem;align-items:center;margin:1.5rem 0 2rem;">
<div style="flex:1.3 1 380px;min-width:0;display:flex;gap:0.4rem;">
<div style="flex:1 1 0;min-width:0;"><video class="zoomvid" src="/assets/images/projects/bringbackbaxter/crate_r4/main.mp4?v=4" poster="/assets/images/projects/bringbackbaxter/crate_r4/main.jpg?v=4" style="width:100%;height:auto;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline preload="metadata" aria-label="Round 4 policy stacking the crates: overhead camera, with a close-up inset while the top crate is set down."></video></div>
<div style="flex:0.43 1 0;min-width:0;display:flex;flex-direction:column;gap:0.4rem;"><div style="position:relative;"><video class="zoomvid" src="/assets/images/projects/bringbackbaxter/crate_r4/left_wrist.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/crate_r4/left_wrist.jpg" style="width:100%;height:auto;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline preload="metadata" aria-label="Left wrist camera during the same run."></video><span style="position:absolute;left:4px;bottom:3px;font-size:0.7rem;color:#fff;text-shadow:0 0 3px #000;">left wrist</span></div><div style="position:relative;"><video class="zoomvid" src="/assets/images/projects/bringbackbaxter/crate_r4/right_wrist.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/crate_r4/right_wrist.jpg" style="width:100%;height:auto;display:block;border-radius:0;margin:0;" autoplay loop muted playsinline preload="metadata" aria-label="Right wrist camera during the same run."></video><span style="position:absolute;left:4px;bottom:3px;font-size:0.7rem;color:#fff;text-shadow:0 0 3px #000;">right wrist</span></div></div>
</div>
<div style="flex:1.4 1 420px;min-width:0;"><svg class="stepchart" viewBox="0 0 760 250" role="img" aria-label="Average number of crate task steps the policy completes before intervention, out of 8: round 1, 1.1; round 2, 1.6; round 3, 4.8; round 4, 5.9." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><text x="110" y="16" font-size="13.5">average steps completed before intervention</text><line x1="110.0" y1="30" x2="110.0" y2="206" stroke="#ccc" stroke-width="0.8"/><line x1="183.8" y1="30" x2="183.8" y2="206" stroke="#ccc" stroke-width="0.8" stroke-dasharray="2 3"/><line x1="257.5" y1="30" x2="257.5" y2="206" stroke="#ccc" stroke-width="0.8" stroke-dasharray="2 3"/><line x1="331.2" y1="30" x2="331.2" y2="206" stroke="#ccc" stroke-width="0.8" stroke-dasharray="2 3"/><line x1="405.0" y1="30" x2="405.0" y2="206" stroke="#ccc" stroke-width="0.8"/><line x1="478.8" y1="30" x2="478.8" y2="206" stroke="#ccc" stroke-width="0.8" stroke-dasharray="2 3"/><line x1="552.5" y1="30" x2="552.5" y2="206" stroke="#ccc" stroke-width="0.8" stroke-dasharray="2 3"/><line x1="626.2" y1="30" x2="626.2" y2="206" stroke="#ccc" stroke-width="0.8" stroke-dasharray="2 3"/><line x1="700.0" y1="30" x2="700.0" y2="206" stroke="#ccc" stroke-width="0.8"/><text x="146.9" y="224" font-size="13" text-anchor="middle">grab 1</text><text x="220.6" y="224" font-size="13" text-anchor="middle">lift 1</text><text x="294.4" y="224" font-size="13" text-anchor="middle">carry 1</text><text x="368.1" y="224" font-size="13" text-anchor="middle">stack 1</text><text x="441.9" y="224" font-size="13" text-anchor="middle">grab 2</text><text x="515.6" y="224" font-size="13" text-anchor="middle">lift 2</text><text x="589.4" y="224" font-size="13" text-anchor="middle">carry 2</text><text x="663.1" y="224" font-size="13" text-anchor="middle">stack 2</text><text x="257.5" y="244" font-size="12.5" fill="#777" text-anchor="middle">first crate</text><text x="552.5" y="244" font-size="12.5" fill="#777" text-anchor="middle">second crate</text><text x="100" y="56.5" font-size="13.5" text-anchor="end">round 1</text><rect class="sc" style="--i:0" x="110" y="39.0" width="84.8" height="26" fill="#b9dcb5"/><text class="sl" style="--i:0" x="200.8" y="56.5" font-size="13">1.1</text><text x="100" y="100.5" font-size="13.5" text-anchor="end">round 2</text><rect class="sc" style="--i:1" x="110" y="83.0" width="118.0" height="26" fill="#7cbf76"/><text class="sl" style="--i:1" x="234.0" y="100.5" font-size="13">1.6</text><text x="100" y="144.5" font-size="13.5" text-anchor="end">round 3</text><rect class="sc" style="--i:2" x="110" y="127.0" width="354.0" height="26" fill="#3f9a3c"/><text class="sl" style="--i:2" x="470.0" y="144.5" font-size="13">4.8</text><text x="100" y="188.5" font-size="13.5" text-anchor="end">round 4</text><rect class="sc" style="--i:3" x="110" y="171.0" width="435.1" height="26" fill="#1e6b2a"/><text class="sl" style="--i:3" x="551.1" y="188.5" font-size="13">5.9</text></svg></div>
</div>

### Sweeping
{: style="border-bottom:1px solid #d0d0d0;padding-bottom:0.6rem;"}

The sweeping task is to brush the cubes into the dustpan and empty the pan into the bin. The base policy got the cubes into the pan in 2 of 10 trials and finished once. After one round of corrections it got them into the pan every time and finished 6 of 10.

<div style="display:flex;flex-wrap:wrap;justify-content:center;align-items:flex-start;gap:1.5rem;margin:2rem auto;">
<figure style="flex:1 1 300px;max-width:420px;min-width:0;margin:0;">
  <video class="sweepvid" src="/assets/images/projects/bringbackbaxter/sweep_eval/base.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/sweep_eval/base.jpg?v=2" style="width:100%;height:auto;aspect-ratio:560/312;display:block;border-radius:0;margin:0 0 0.75rem;" autoplay loop muted playsinline preload="metadata" aria-label="Overhead camera, first three trials back to back, base policy, played at twice real speed."></video>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Base, Brush Set A: cubes in pan 2/10, cubes in bin 1/10, success 1/10." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-base" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Base, Brush Set A</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><g class="sb" style="--i:0"><rect x="78.3" y="208.0" width="66.8" height="42.0" fill="#e6e6e6" stroke="#222" stroke-width="1"/><rect x="78.3" y="208.0" width="66.8" height="42.0" fill="url(#h-base)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:0" x="111.7" y="201.0" font-size="14" text-anchor="middle">2/10</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">cubes in pan</text><g class="sb" style="--i:1"><rect x="197.6" y="229.0" width="66.8" height="21.0" fill="#b0b0b0" stroke="#222" stroke-width="1"/><rect x="197.6" y="229.0" width="66.8" height="21.0" fill="url(#h-base)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:1" x="231.0" y="222.0" font-size="14" text-anchor="middle">1/10</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">cubes in bin</text><g class="sb" style="--i:2"><rect x="316.9" y="229.0" width="66.8" height="21.0" fill="#2e7d32" stroke="#2e7d32" stroke-width="1"/></g><text class="sv" style="--i:2" x="350.3" y="222.0" font-size="14" text-anchor="middle">1/10</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
<figure style="flex:1 1 300px;max-width:420px;min-width:0;margin:0;">
  <video class="sweepvid" src="/assets/images/projects/bringbackbaxter/sweep_eval/round1.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/sweep_eval/round1.jpg?v=2" style="width:100%;height:auto;aspect-ratio:560/312;display:block;border-radius:0;margin:0 0 0.75rem;" autoplay loop muted playsinline preload="metadata" aria-label="Overhead camera, first three trials back to back, round 1 policy, played at twice real speed."></video>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Round 1, Brush Set A: cubes in pan 10/10, cubes in bin 6/10, success 6/10." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-round1" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Round 1, Brush Set A</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><g class="sb" style="--i:0"><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="#e6e6e6" stroke="#222" stroke-width="1"/><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="url(#h-round1)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:0" x="111.7" y="33.0" font-size="14" text-anchor="middle">10/10</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">cubes in pan</text><g class="sb" style="--i:1"><rect x="197.6" y="124.0" width="66.8" height="126.0" fill="#b0b0b0" stroke="#222" stroke-width="1"/><rect x="197.6" y="124.0" width="66.8" height="126.0" fill="url(#h-round1)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:1" x="231.0" y="117.0" font-size="14" text-anchor="middle">6/10</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">cubes in bin</text><g class="sb" style="--i:2"><rect x="316.9" y="124.0" width="66.8" height="126.0" fill="#2e7d32" stroke="#2e7d32" stroke-width="1"/></g><text class="sv" style="--i:2" x="350.3" y="117.0" font-size="14" text-anchor="middle">6/10</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
</div>

#### Adapting to Brush Set B

<div style="display:flex;flex-wrap:wrap;gap:2rem;align-items:center;margin:1rem 0 1.5rem;">
<div style="flex:1 1 280px;min-width:0;" markdown="1">

Swapping Brush Set A for Brush Set B, a dustpan and brush the policy never saw, left the round 1 policy at 1/10 successes. One round of 10 correction episodes raised success from 10% to 70% (1/10 to 7/10).

</div>
<div style="flex:0 1 420px;min-width:0;"><img src="/assets/images/projects/bringbackbaxter/figures/brush_swap.jpg" alt="Baxter holding Brush Set A, the blue dustpan and brush, and the same robot holding Brush Set B, a grey dustpan and a different brush." style="width:100%;max-width:420px;height:auto;display:block;margin:0 auto;border:none;box-shadow:none;"><div style="display:flex;max-width:420px;margin:0.4rem auto 0;font-weight:bold;font-size:0.9rem;"><div style="flex:553 1 0;text-align:center;">Brush Set A</div><div style="flex:90 1 0;"></div><div style="flex:588 1 0;text-align:center;">Brush Set B</div></div></div>
</div>

<div style="margin:2.5rem 0 1rem;padding-top:0.6rem;border-top:1px solid #d0d0d0;font-size:1.1rem;font-weight:600;color:#111;">Corrections</div>

The ten correction episodes added up to 3 minutes of human driving over 14 minutes of robot time, and training on them took 20 minutes. Within the episodes, the policy drove 61% of the time. In episode 3, shown first, the policy sweeps the cubes into the pan on its own, then a person takes both arms to lift the pan and empty it into the bin. Click a row in the timeline to play that episode.

<div style="display:flex;flex-wrap:wrap;gap:2rem;align-items:center;justify-content:center;margin:1.5rem 0 2rem;">
<div style="flex:1 1 320px;max-width:420px;min-width:0;">
<div class="ix-player" id="brushb-player" data-default="1/3"><video muted playsinline loop preload="metadata" poster="/assets/images/projects/bringbackbaxter/sweep-brushb-player-poster.jpg" aria-label="Overhead camera of the selected Brush Set B episode."></video><span class="ix-player-tag">policy</span></div>
<div class="ix-player-bar"><span class="ix-player-cap">Round 1<span class="ix-sep"></span>Episode 3</span><button type="button" class="ix-step ix-prev" aria-label="Previous episode"></button><button type="button" class="ix-step ix-next" aria-label="Next episode"></button><button type="button" class="ix-speed" data-rate="1" aria-pressed="false" aria-label="Real speed">1&times;</button><button type="button" class="ix-speed" data-rate="2" aria-pressed="true" aria-label="Twice real speed">2&times;</button></div>
</div>
<div style="flex:1 1 380px;max-width:480px;min-width:0;">
{% include intervention-explorer.html show="10" player="brushb-player" data="sweep_brushb_interventions" videos="/assets/images/projects/bringbackbaxter/sweep_brushb/" %}
</div>
</div>

<div style="margin:2.5rem 0 1rem;padding-top:0.6rem;border-top:1px solid #d0d0d0;font-size:1.1rem;font-weight:600;color:#111;">Rollout</div>

<div style="display:flex;flex-wrap:wrap;justify-content:center;align-items:flex-start;gap:1rem;margin:2rem auto;">
<figure style="flex:1 1 220px;max-width:300px;min-width:0;margin:0;">
  <video class="sweepvid" src="/assets/images/projects/bringbackbaxter/sweep_eval/brushb_base.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/sweep_eval/brushb_base.jpg?v=2" style="width:100%;height:auto;aspect-ratio:560/312;display:block;border-radius:0;margin:0 0 0.75rem;" autoplay loop muted playsinline preload="metadata" aria-label="Overhead camera, first three trials back to back, round 1 on Brush Set B, played at twice real speed."></video>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Round 1, Brush Set B: cubes in pan 10/10, cubes in bin 2/10, success 1/10." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-brushb_base" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Round 1, Brush Set B</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><g class="sb" style="--i:0"><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="#e6e6e6" stroke="#222" stroke-width="1"/><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="url(#h-brushb_base)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:0" x="111.7" y="33.0" font-size="14" text-anchor="middle">10/10</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">cubes in pan</text><g class="sb" style="--i:1"><rect x="197.6" y="208.0" width="66.8" height="42.0" fill="#b0b0b0" stroke="#222" stroke-width="1"/><rect x="197.6" y="208.0" width="66.8" height="42.0" fill="url(#h-brushb_base)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:1" x="231.0" y="201.0" font-size="14" text-anchor="middle">2/10</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">cubes in bin</text><g class="sb" style="--i:2"><rect x="316.9" y="229.0" width="66.8" height="21.0" fill="#2e7d32" stroke="#2e7d32" stroke-width="1"/></g><text class="sv" style="--i:2" x="350.3" y="222.0" font-size="14" text-anchor="middle">1/10</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
<figure style="flex:1 1 220px;max-width:300px;min-width:0;margin:0;">
  <video class="sweepvid" src="/assets/images/projects/bringbackbaxter/sweep_eval/brushb_round1.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/sweep_eval/brushb_round1.jpg?v=2" style="width:100%;height:auto;aspect-ratio:560/312;display:block;border-radius:0;margin:0 0 0.75rem;" autoplay loop muted playsinline preload="metadata" aria-label="Overhead camera, first three trials back to back, round 2 on Brush Set B, played at twice real speed."></video>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Round 2, Brush Set B: cubes in pan 10/10, cubes in bin 7/10, success 7/10." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-brushb_round1" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Round 2, Brush Set B</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><g class="sb" style="--i:0"><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="#e6e6e6" stroke="#222" stroke-width="1"/><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="url(#h-brushb_round1)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:0" x="111.7" y="33.0" font-size="14" text-anchor="middle">10/10</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">cubes in pan</text><g class="sb" style="--i:1"><rect x="197.6" y="103.0" width="66.8" height="147.0" fill="#b0b0b0" stroke="#222" stroke-width="1"/><rect x="197.6" y="103.0" width="66.8" height="147.0" fill="url(#h-brushb_round1)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:1" x="231.0" y="96.0" font-size="14" text-anchor="middle">7/10</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">cubes in bin</text><g class="sb" style="--i:2"><rect x="316.9" y="103.0" width="66.8" height="147.0" fill="#2e7d32" stroke="#2e7d32" stroke-width="1"/></g><text class="sv" style="--i:2" x="350.3" y="96.0" font-size="14" text-anchor="middle">7/10</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
<figure style="flex:1 1 220px;max-width:300px;min-width:0;margin:0;">
  <video class="sweepvid" src="/assets/images/projects/bringbackbaxter/sweep_eval/brushb_round1_oldbrush.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/sweep_eval/brushb_round1_oldbrush.jpg?v=2" style="width:100%;height:auto;aspect-ratio:560/312;display:block;border-radius:0;margin:0 0 0.75rem;" autoplay loop muted playsinline preload="metadata" aria-label="Overhead camera, trials 1, 6 and 8 back to back, round 2 policy on Brush Set A, played at twice real speed."></video>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Round 2, Brush Set A: cubes in pan 10/10, cubes in bin 7/10, success 6/10." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-brushb_round1_oldbrush" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Round 2, Brush Set A</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><g class="sb" style="--i:0"><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="#e6e6e6" stroke="#222" stroke-width="1"/><rect x="78.3" y="40.0" width="66.8" height="210.0" fill="url(#h-brushb_round1_oldbrush)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:0" x="111.7" y="33.0" font-size="14" text-anchor="middle">10/10</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">cubes in pan</text><g class="sb" style="--i:1"><rect x="197.6" y="103.0" width="66.8" height="147.0" fill="#b0b0b0" stroke="#222" stroke-width="1"/><rect x="197.6" y="103.0" width="66.8" height="147.0" fill="url(#h-brushb_round1_oldbrush)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:1" x="231.0" y="96.0" font-size="14" text-anchor="middle">7/10</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">cubes in bin</text><g class="sb" style="--i:2"><rect x="316.9" y="124.0" width="66.8" height="126.0" fill="#2e7d32" stroke="#2e7d32" stroke-width="1"/></g><text class="sv" style="--i:2" x="350.3" y="117.0" font-size="14" text-anchor="middle">6/10</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
</div>

Back on Brush Set A, the round 2 policy still finished 6 of 10, the same as round 1. In this test, learning the new set did not cost the old one.

#### Adapting to Real Trash

<!-- TODO: run the real-trash round, then replace the placeholders with the eval clips and results. -->
Real trash is the next test. The round 2 policy got trash into the pan once in 10 trials and never finished. A third round of corrections on real trash comes next.

<div style="display:flex;flex-wrap:wrap;justify-content:center;align-items:flex-start;gap:1.5rem;margin:2rem auto;">
<figure style="flex:1 1 300px;max-width:420px;min-width:0;margin:0;">
  <video class="sweepvid" src="/assets/images/projects/bringbackbaxter/sweep_eval/trash_round2.mp4?v=2" poster="/assets/images/projects/bringbackbaxter/sweep_eval/trash_round2.jpg?v=2" style="width:100%;height:auto;aspect-ratio:560/312;display:block;border-radius:0;margin:0 0 0.75rem;" autoplay loop muted playsinline preload="metadata" aria-label="Overhead camera, last three trials back to back, round 2 policy on real trash, played at twice real speed."></video>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Round 2, real trash: trash in pan 1/10, trash in bin 1/10, success 0/10." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-trash_before" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Round 2, real trash</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><g class="sb" style="--i:0"><rect x="78.3" y="229.0" width="66.8" height="21.0" fill="#e6e6e6" stroke="#222" stroke-width="1"/><rect x="78.3" y="229.0" width="66.8" height="21.0" fill="url(#h-trash_before)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:0" x="111.7" y="222.0" font-size="14" text-anchor="middle">1/10</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">trash in pan</text><g class="sb" style="--i:1"><rect x="197.6" y="229.0" width="66.8" height="21.0" fill="#b0b0b0" stroke="#222" stroke-width="1"/><rect x="197.6" y="229.0" width="66.8" height="21.0" fill="url(#h-trash_before)" stroke="#222" stroke-width="1"/></g><text class="sv" style="--i:1" x="231.0" y="222.0" font-size="14" text-anchor="middle">1/10</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">trash in bin</text><g class="sb" style="--i:2"><rect x="316.9" y="250.0" width="66.8" height="0.0" fill="#2e7d32" stroke="#2e7d32" stroke-width="1"/></g><text class="sv" style="--i:2" x="350.3" y="243.0" font-size="14" text-anchor="middle">0/10</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
<figure style="flex:1 1 300px;max-width:420px;min-width:0;margin:0;">
  <div style="width:100%;aspect-ratio:560/312;background:#eee;display:flex;align-items:center;justify-content:center;color:#999;font-size:0.9rem;margin:0 0 0.75rem;"></div>
  <svg class="sweepbars" viewBox="0 0 420 300" role="img" aria-label="Round 3, real trash: not yet run." style="width:100%;height:auto;display:block;font-family:'LM Roman 10','Latin Modern Roman',serif;"><defs><pattern id="h-trash_round3" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="8" stroke="#222" stroke-width="1"/></pattern></defs><text x="231.0" y="18" font-size="15" text-anchor="middle">Round 3, real trash</text><line x1="52" y1="40" x2="52" y2="250" stroke="#000" stroke-width="0.8"/><line x1="52" y1="250" x2="410" y2="250" stroke="#000" stroke-width="0.8"/><line x1="48" y1="250.0" x2="52" y2="250.0" stroke="#000" stroke-width="0.8"/><text x="44" y="254.5" font-size="13" text-anchor="end">0</text><line x1="48" y1="197.5" x2="52" y2="197.5" stroke="#000" stroke-width="0.8"/><text x="44" y="202.0" font-size="13" text-anchor="end">25</text><line x1="48" y1="145.0" x2="52" y2="145.0" stroke="#000" stroke-width="0.8"/><text x="44" y="149.5" font-size="13" text-anchor="end">50</text><line x1="48" y1="92.5" x2="52" y2="92.5" stroke="#000" stroke-width="0.8"/><text x="44" y="97.0" font-size="13" text-anchor="end">75</text><line x1="48" y1="40.0" x2="52" y2="40.0" stroke="#000" stroke-width="0.8"/><text x="44" y="44.5" font-size="13" text-anchor="end">100</text><text transform="translate(16,145.0) rotate(-90)" font-size="13.5" text-anchor="middle">success rate (%)</text><text x="111.7" y="269" font-size="13.5" text-anchor="middle">trash in pan</text><text x="231.0" y="269" font-size="13.5" text-anchor="middle">trash in bin</text><text x="350.3" y="269" font-size="13.5" text-anchor="middle">success</text></svg>
</figure>
</div>

## Limitations and Future Work

Each condition was evaluated with a limited number of trials, so the results need to be confirmed with more trials. A more thorough evaluation of replay mixtures on real robot rollouts is also needed, and the method should be tested on more tasks. Next, I aim to reproduce these results on Sawyer.

## References

<div class="refs">
<div class="refs-box">
<p class="ref" id="ref-1"><span class="ref-n">[1]</span> <span class="ref-t">S. Grossberg, "<a href="https://doi.org/10.1037/0033-295X.87.1.1">How does a brain build a cognitive code?</a>," <i>Psychol. Rev.</i>, vol. 87, no. 1, pp. 1&ndash;51, 1980.</span></p>
<p class="ref" id="ref-2"><span class="ref-n">[2]</span> <span class="ref-t">C. Chi <i>et al.</i>, "<a href="https://arxiv.org/abs/2303.04137">Diffusion Policy: Visuomotor policy learning via action diffusion</a>," in <i>Proc. Robot.: Sci. Syst. (RSS)</i>, 2023.</span></p>
<p class="ref" id="ref-3"><span class="ref-n">[3]</span> <span class="ref-t">N. Carion <i>et al.</i>, "<a href="https://arxiv.org/abs/2511.16719">SAM 3: Segment anything with concepts</a>," in <i>Proc. Int. Conf. Learn. Represent. (ICLR)</i>, 2026.</span></p>
<p class="ref" id="ref-4"><span class="ref-n">[4]</span> <span class="ref-t">R. Suvorov <i>et al.</i>, "<a href="https://arxiv.org/abs/2109.07161">Resolution-robust large mask inpainting with Fourier convolutions</a>," in <i>Proc. IEEE/CVF Winter Conf. Appl. Comput. Vis. (WACV)</i>, 2022, pp. 2149–2159.</span></p>
<p class="ref" id="ref-5"><span class="ref-n">[5]</span> <span class="ref-t">P. de Haan, D. Jayaraman, and S. Levine, "<a href="https://arxiv.org/abs/1905.11979">Causal confusion in imitation learning</a>," in <i>Adv. Neural Inf. Process. Syst. (NeurIPS)</i>, 2019.</span></p>
<p class="ref" id="ref-6"><span class="ref-n">[6]</span> <span class="ref-t">C. Chen, Z. Yu, H. Choi, M. Cutkosky, and J. Bohg, "<a href="https://arxiv.org/abs/2501.10356">DexForce: Extracting force-informed actions from kinesthetic demonstrations for dexterous manipulation</a>," 2025, arXiv:2501.10356.</span></p>
<p class="ref" id="ref-7"><span class="ref-n">[7]</span> <span class="ref-t">D. Zhang, C. Yuan, C. Wen, H. Zhang, J. Zhao, and Y. Gao, "<a href="https://arxiv.org/abs/2505.01974">KineDex: Learning tactile-informed visuomotor policies via kinesthetic teaching for dexterous manipulation</a>," in <i>Proc. Conf. Robot Learn. (CoRL)</i>, 2025.</span></p>
<p class="ref" id="ref-8"><span class="ref-n">[8]</span> <span class="ref-t">S. Zhou, C. Li, K. C. K. Chan, and C. C. Loy, "<a href="https://arxiv.org/abs/2309.03897">ProPainter: Improving propagation and transformer for video inpainting</a>," in <i>Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV)</i>, 2023.</span></p>
<p class="ref" id="ref-9"><span class="ref-n">[9]</span> <span class="ref-t">A. Telea, "<a href="https://doi.org/10.1080/10867651.2004.10487596">An image inpainting technique based on the fast marching method</a>," <i>J. Graph. Tools</i>, vol. 9, no. 1, pp. 23–34, 2004, doi: 10.1080/10867651.2004.10487596.</span></p>
<p class="ref" id="ref-10"><span class="ref-n">[10]</span> <span class="ref-t">B. Zi <i>et al.</i>, "<a href="https://arxiv.org/abs/2505.24873">MiniMax-Remover: Taming bad noise helps video object removal</a>," 2025, arXiv:2505.24873.</span></p>
<p class="ref" id="ref-11"><span class="ref-n">[11]</span> <span class="ref-t">Y. Fu, Y. Zheng, Z. Dai, and H. Ding, "<a href="https://arxiv.org/abs/2603.19224">EffectErase: Joint video object removal and insertion for high-quality effect erasing</a>," in <i>Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR)</i>, 2026.</span></p>
<p class="ref" id="ref-12"><span class="ref-n">[12]</span> <span class="ref-t">T. Kroeger, R. Timofte, D. Dai, and L. Van Gool, "<a href="https://arxiv.org/abs/1603.03590">Fast optical flow using dense inverse search</a>," in <i>Proc. Eur. Conf. Comput. Vis. (ECCV)</i>, 2016, pp. 471–488.</span></p>
<p class="ref" id="ref-13"><span class="ref-n">[13]</span> <span class="ref-t">B. Jones, "Dissecting and open-sourcing multitask diffusion transformer policy," <i>Substack</i>, 2025. [Online]. Available: <a href="https://brysonkjones.substack.com/p/dissecting-and-open-sourcing-multitask-diffusion-transformer-policy">https://brysonkjones.substack.com/p/dissecting-and-open-sourcing-multitask-diffusion-transformer-policy</a></span></p>
<p class="ref" id="ref-14"><span class="ref-n">[14]</span> <span class="ref-t">M. Kelly, C. Sidrane, K. Driggs-Campbell, and M. J. Kochenderfer, "<a href="https://arxiv.org/abs/1810.02890">HG-DAgger: Interactive imitation learning with human experts</a>," in <i>Proc. IEEE Int. Conf. Robot. Autom. (ICRA)</i>, 2019.</span></p>
<p class="ref" id="ref-15"><span class="ref-n">[15]</span> <span class="ref-t">H. Liu, S. Nasiriany, L. Zhang, Z. Bao, and Y. Zhu, "<a href="https://arxiv.org/abs/2211.08416">Robot learning on the job: Human-in-the-loop autonomy and learning during deployment</a>," in <i>Proc. Robot.: Sci. Syst. (RSS)</i>, 2023.</span></p>
<p class="ref" id="ref-16"><span class="ref-n">[16]</span> <span class="ref-t">Z. Hu <i>et al.</i>, "<a href="https://arxiv.org/abs/2509.07953">RaC: Robot learning for long-horizon tasks by scaling recovery and correction</a>," arXiv:2509.07953, 2025.</span></p>
<p class="ref" id="ref-17"><span class="ref-n">[17]</span> <span class="ref-t">X. Xu, Y. Hou, C. Xin, Z. Liu, and S. Song, "<a href="https://arxiv.org/abs/2506.16685">Compliant residual DAgger: Improving real-world contact-rich manipulation with human corrections</a>," arXiv:2506.16685, 2025.</span></p>
<p class="ref" id="ref-18"><span class="ref-n">[18]</span> <span class="ref-t">E. Welte, Y. Shi, R. Wolf, M. Gilles, and R. Rayyes, "<a href="https://arxiv.org/abs/2602.22056">FlowCorrect: Efficient interactive correction of generative flow policies for robotic manipulation</a>," in <i>Proc. IEEE/RSJ Int. Conf. Intell. Robots Syst. (IROS)</i>, 2026.</span></p>
<p class="ref" id="ref-19"><span class="ref-n">[19]</span> <span class="ref-t">M. Murray <i>et al.</i>, "<a href="https://microsoft.github.io/FlowDAgger/">FlowDAgger: Human-in-the-loop adaptation of generative robot policies in latent space</a>," in <i>Proc. Conf. Robot Learn. (CoRL)</i>, 2026.</span></p>
<p class="ref" id="ref-20"><span class="ref-n">[20]</span> <span class="ref-t">A. Ibrahim, B. Thérien, K. Gupta, M. L. Richter, Q. Anthony, T. Lesort, E. Belilovsky, and I. Rish, "<a href="https://arxiv.org/abs/2403.08763">Simple and scalable strategies to continually pre-train large language models</a>," arXiv:2403.08763, 2024.</span></p>
<p class="ref" id="ref-21"><span class="ref-n">[21]</span> <span class="ref-t">A. Hägele, E. Bakouch, A. Kosson, L. B. Allal, L. Von Werra, and M. Jaggi, "<a href="https://arxiv.org/abs/2405.18392">Scaling laws and compute-optimal training beyond fixed training durations</a>," in <i>Proc. Adv. Neural Inf. Process. Syst. (NeurIPS)</i>, 2024.</span></p>
<p class="ref" id="ref-22"><span class="ref-n">[22]</span> <span class="ref-t">J. L. McClelland, B. L. McNaughton, and R. C. O'Reilly, "<a href="https://doi.org/10.1037/0033-295X.102.3.419">Why there are complementary learning systems in the hippocampus and neocortex: Insights from the successes and failures of connectionist models of learning and memory</a>," <i>Psychol. Rev.</i>, vol. 102, no. 3, pp. 419–457, 1995, doi: 10.1037/0033-295X.102.3.419.</span></p>
<p class="ref" id="ref-23"><span class="ref-n">[23]</span> <span class="ref-t">A. Ibrahim <i>et al.</i>, "<a href="https://arxiv.org/abs/2403.08763">Simple and scalable strategies to continually pre-train large language models</a>," 2024, arXiv:2403.08763.</span></p>
<p class="ref" id="ref-24"><span class="ref-n">[24]</span> <span class="ref-t">J. Zhu <i>et al.</i>, "<a href="https://arxiv.org/abs/2605.26820">Can vision-language-action models learn from real-world data continually without forgetting?</a>," arXiv:2605.26820, 2026.</span></p>
<div class="refs-fade" aria-hidden="true"></div>
</div>
<button type="button" class="refs-more" aria-expanded="false"></button>
</div>

<style>
.refs-box { position: relative; overflow: hidden; }
.refs.collapsed .refs-box { overflow-y: auto; }
.refs .ref { display: flex; gap: 0.6rem; margin: 0 0 0.6rem; font-size: 0.85rem; line-height: 1.5; }
.refs .ref-n { flex: none; min-width: 2.2rem; color: #555; }
.refs-fade { position: sticky; bottom: 0; height: 4rem; margin-top: -4rem; pointer-events: none;
  background: linear-gradient(to bottom, rgba(255,255,255,0), #fff); }
.refs:not(.collapsed) .refs-fade { display: none; }
.refs-more { display: block; margin: 0.6rem auto 0; padding: 0.3rem 0.9rem; font: inherit; font-size: 0.85rem;
  color: #444; background: none; border: 1px solid #ccc; border-radius: 0; cursor: pointer; }
.refs-more:hover { color: #000; border-color: #888; }
</style>

<script>
(function () {
  // Show the first three references; the rest fade out below and can be scrolled or expanded.
  const refs = document.currentScript.previousElementSibling.previousElementSibling;
  const box = refs.querySelector('.refs-box'), btn = refs.querySelector('.refs-more');
  const items = [...box.querySelectorAll('.ref')];
  if (items.length <= 3) { btn.remove(); box.querySelector('.refs-fade').remove(); return; }
  const set = (open) => {
    refs.classList.toggle('collapsed', !open);
    box.style.maxHeight = open ? 'none' : (items[3].offsetTop + 28) + 'px';
    btn.setAttribute('aria-expanded', open);
    btn.textContent = open ? 'Show fewer' : 'Show all ' + items.length + ' references';
  };
  btn.addEventListener('click', () => set(refs.classList.contains('collapsed')));
  // A numbered citation in the text opens the list and scrolls to its entry.
  document.addEventListener('click', (ev) => {
    const a = ev.target.closest('a[href^="#ref-"]'); if (!a) return;
    const el = document.getElementById(a.getAttribute('href').slice(1)); if (!el) return;
    ev.preventDefault(); set(true); el.scrollIntoView({ behavior: 'smooth', block: 'center' });
  });
  set(false);
  addEventListener('resize', () => { if (refs.classList.contains('collapsed')) set(false); });
})();
</script>

<div class="zoom" hidden><img alt=""><video muted loop playsinline hidden></video></div>
<style>
.project-content img.zoomable { cursor: zoom-in; }
.project-content a.zoomlink { color: #0b5cad; cursor: zoom-in; white-space: nowrap; }
.project-content a.zoomlink svg { margin-left: 0.25em; vertical-align: 0.05em; }
.project-content a.zoomlink:hover { text-decoration: underline; }
.zoom { position: fixed; inset: 0; z-index: 2000; background: rgba(0,0,0,.88); display: flex; align-items: center; justify-content: center; cursor: zoom-out; padding: 2vh 2vw; }
.zoom[hidden] { display: none; }
.zoom img, .zoom video { width: 96vw; height: 96vh; object-fit: contain; margin: 0 !important; border: 0 !important; box-shadow: none !important; }
.project-content video.zoomvid { cursor: zoom-in; }
</style>
<script>
(function () {
  // Any figure image opens full screen; images inside links keep their link.
  const box = document.querySelector('.zoom'), big = box.querySelector('img'), bigv = box.querySelector('video');
  const close = () => { box.hidden = true; big.removeAttribute('src'); bigv.pause(); bigv.removeAttribute('src'); bigv.hidden = true; big.hidden = false; };
  // Videos marked zoomvid open full screen too, continuing from the same moment.
  document.querySelectorAll('.project-content video.zoomvid').forEach((v) => v.addEventListener('click', () => {
    big.hidden = true; bigv.hidden = false; bigv.src = v.currentSrc || v.src;
    bigv.currentTime = v.currentTime; bigv.play().catch(() => {}); box.hidden = false;
  }));
  document.querySelectorAll('.project-content img').forEach((im) => {
    if (im.closest('a, .zoom, .ix')) return;
    im.classList.add('zoomable');
    im.addEventListener('click', () => { big.src = im.currentSrc || im.src; big.alt = im.alt; box.hidden = false; });
  });
  document.querySelectorAll('.project-content a.zoomlink').forEach((a) => a.addEventListener('click', (e) => {
    e.preventDefault(); big.src = a.href; big.alt = a.textContent; box.hidden = false;
  }));
  box.addEventListener('click', close);
  addEventListener('keydown', (e) => { if (e.key === 'Escape' && !box.hidden) close(); });
})();
</script>

<style>
/* Each series draws left to right in turn (--i), its markers appearing as the line reaches them (--j). */
.cupchart .cs path:first-of-type { stroke-dasharray: 1; stroke-dashoffset: 1; }
.cupchart .cm, .cupchart .cl { opacity: 0; }
.stepchart .sc { transform: scaleX(0); transform-box: fill-box; transform-origin: left; }
.stepchart .sl { opacity: 0; }
.stepchart.play .sc { animation: sc-grow 0.9s ease-out forwards; animation-delay: calc(var(--i) * 0.6s); }
.stepchart.play .sl { animation: cs-show .3s forwards; animation-delay: calc(var(--i) * 0.6s + 0.9s); }
@keyframes sc-grow { to { transform: scaleX(1); } }
.sweepbars .sb { transform: scaleY(0); transform-box: fill-box; transform-origin: bottom; }
.sweepbars .sv { opacity: 0; }
.sweepbars.play .sb { animation: sb-grow 0.8s ease-out forwards; animation-delay: calc(var(--i) * 0.45s); }
.sweepbars.play .sv { animation: cs-show .3s forwards; animation-delay: calc(var(--i) * 0.45s + 0.8s); }
@keyframes sb-grow { to { transform: scaleY(1); } }
.cupchart.play .cs path:first-of-type { animation: cs-draw 1.1s ease-in-out forwards; animation-delay: calc(var(--i) * 1.3s); }
.cupchart.play .cm { animation: cs-show .2s forwards; animation-delay: calc(var(--i) * 1.3s + var(--j) * 0.5s); }
.cupchart.play .cl { animation: cs-show .3s forwards; animation-delay: calc(var(--i) * 1.3s + 1.1s); }
@keyframes cs-draw { to { stroke-dashoffset: 0; } }
@keyframes cs-show { to { opacity: 1; } }
@media (prefers-reduced-motion: reduce) { .stepchart .sc { transform: none; } .stepchart .sl { opacity: 1; } .sweepbars .sb { transform: none; } .sweepbars .sv { opacity: 1; } .sweepbars.play * { animation: none !important; } .stepchart.play * { animation: none !important; } .cupchart .cs path:first-of-type { stroke-dashoffset: 0; } .cupchart .cm, .cupchart .cl { opacity: 1; } .cupchart.play * { animation: none !important; } }
</style>
<script>
(function () {
  // Crate rollout: the wrist clips follow the main clip, and all three loop together.
  const main = document.querySelector('video[src*="crate_r4/main"]');
  if (main) {
    const wrists = [...document.querySelectorAll('video[src*="crate_r4/"]')].filter((v) => v !== main);
    main.loop = false; wrists.forEach((v) => { v.loop = false; });
    main.addEventListener('ended', () => { main.currentTime = 0; main.play().catch(() => {}); });
    main.addEventListener('timeupdate', () => wrists.forEach((v) => {
      if (Math.abs(v.currentTime - main.currentTime) > 0.25) v.currentTime = main.currentTime;
      if (v.paused && !main.paused) v.play().catch(() => {});
    }));
  }
  // Clicking any other looping video pauses or resumes it.
  document.querySelectorAll('.project-content video').forEach((v) => {
    if (v.controls || v.classList.contains('zoomvid') || v.closest('.zoom, .ix-player') || /crate_r4\//.test(v.src)) return;
    v.style.cursor = 'pointer';
    v.addEventListener('click', () => { if (v.paused) v.play().catch(() => {}); else v.pause(); });
  });
  document.querySelectorAll('.cupchart, .stepchart, .sweepbars').forEach((c) => {
    new IntersectionObserver(([e], ob) => { if (e.isIntersecting) { c.classList.add('play'); ob.disconnect(); } }, { threshold: 0.5 }).observe(c);
  });
})();
</script>
