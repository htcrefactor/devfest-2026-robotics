# Grounding Vision-Language Models in the Physical World

**Hands-On Pick-and-Place with Gemini Robotics ER 2**  
Presented by Hyung-Taik Choi on **November 28, 2026**, at [APAC AI for Science DevFest 2026](https://gdgaiforscience.github.io/devfest-program/#hyung-taik-choi).

This repository contains the notebook and slides from the workshop. In Google Colab, you’ll use a simulated Franka Panda arm to explore **grounding**: connecting a natural-language instruction to a location in a camera image. Gemini Robotics ER 2 proposes where to pick and place; a separate scripted controller moves the arm in PyBullet. The simulator checks whether the block actually lands in the tray. A correct prediction and a successful pick-and-place are two different results.

## Run the notebook

1. [Open the workshop notebook in Google Colab](https://colab.research.google.com/github/htcrefactor/APAC-GDG-DevFest-Hands-On/blob/main/Gemini_ER2_Pick_Place_Workshop.ipynb). A **CPU runtime** is enough. No physical robot, GPU, ROS 2, or MoveIt is required.
2. Run the setup cells in **§1**, then choose a mode in **§2** before running that cell:
   - **No API key:** Uncheck the live API option (`USE_LIVE_API`) and run §2. This is a scripted rehearsal with **zero API calls**, not a test of model accuracy.
   - **Live Gemini Robotics ER 2:** Add a Gemini API key as a Colab Secret named `GEMINI_API_KEY` and enable notebook access to that secret. Check the live API option and run §2. Use a project with access to the model. Calls count toward your project’s quota and may incur charges. Never paste the key into a notebook cell.
3. Run **§3–8** in order. Start with pick-and-place, then move the block and compare a stale prediction with one from a fresh image. Finally, compare one camera view with two on a partially occluded target.

Sections 9–10 and the appendices are optional. They cover comparing thinking levels, changing a visual reference, triangulation, and a bounded tool-orchestration demo in simulation.

## What’s in this repository

| File | What it contains |
| --- | --- |
| [Workshop notebook](Gemini_ER2_Pick_Place_Workshop.ipynb) | Runnable Colab exercises, simulator setup, and troubleshooting |
| [Workshop slides (PDF)](DevFest_2026_Gemini_Robotics_ER2_Slides.pdf) | Presentation slides on Gemini Robotics, the hands-on walkthrough, and the debrief |

## Useful links

- [Franka pick-and-place demo in Google AI Studio](https://aistudio.google.com/apps/bundled/robotics_franka_pick_and_place)
- [Gemini Robotics ER overview in Google AI Studio](https://aistudio.google.com/docs/robotics-overview)
- [Gemini Robotics ER 2 playground](https://aistudio.google.com/prompts/new_chat?model=gemini-robotics-er-2-preview)
- [Gemini Robotics ER 2 quickstart notebook](https://colab.research.google.com/github/google-gemini/robotics-samples/blob/main/Getting%20Started/gemini_robotics_er.ipynb)
- [Google DeepMind: Gemini Robotics ER](https://deepmind.google/models/gemini-robotics/embodied-reasoning/)
- [Check your Gemini API project’s rate limits](https://aistudio.google.com/rate-limit)
- # Grounding Vision-Language Models in the Physical World

**Hands-On Pick-and-Place with Gemini Robotics ER 2**  
Presented by Hyung-Taik Choi on **November 28, 2026**, at [APAC AI for Science DevFest 2026](https://gdgaiforscience.github.io/devfest-program/#hyung-taik-choi).

This repository contains the notebook and slides from the workshop. In Google Colab, you’ll use a simulated Franka Panda arm to explore **grounding**: connecting a natural-language instruction to a location in a camera image. Gemini Robotics ER 2 proposes where to pick and place; a separate scripted controller moves the arm in PyBullet. The simulator checks whether the block actually lands in the tray. A correct prediction and a successful pick-and-place are two different results.

## Run the notebook

1. [Open the workshop notebook in Google Colab](https://colab.research.google.com/github/htcrefactor/APAC-GDG-DevFest-Hands-On/blob/main/Gemini_ER2_Pick_Place_Workshop.ipynb). A **CPU runtime** is enough. No physical robot, GPU, ROS 2, or MoveIt is required.
2. Run the setup cells in **§1**, then choose a mode in **§2** before running that cell:
   - **No API key:** Uncheck the live API option (`USE_LIVE_API`) and run §2. This is a scripted rehearsal with **zero API calls**, not a test of model accuracy.
   - **Live Gemini Robotics ER 2:** Add a Gemini API key as a Colab Secret named `GEMINI_API_KEY` and enable notebook access to that secret. Check the live API option and run §2. Use a project with access to the model. Calls count toward your project’s quota and may incur charges. Never paste the key into a notebook cell.
3. Run **§3–8** in order. Start with pick-and-place, then move the block and compare a stale prediction with one from a fresh image. Finally, compare one camera view with two on a partially occluded target.

Sections 9–10 and the appendices are optional. They cover comparing thinking levels, changing a visual reference, triangulation, and a bounded tool-orchestration demo in simulation.

## What’s in this repository

| File | What it contains |
| --- | --- |
| [Workshop notebook](Gemini_ER2_Pick_Place_Workshop.ipynb) | Runnable Colab exercises, simulator setup, and troubleshooting |
| [Workshop slides (PDF)](DevFest_2026_Gemini_Robotics_ER2_Slides.pdf) | Presentation slides on Gemini Robotics, the hands-on walkthrough, and the debrief |

## Useful links

- [Franka pick-and-place demo in Google AI Studio](https://aistudio.google.com/apps/bundled/robotics_franka_pick_and_place)
- [Gemini Robotics ER overview in Google AI Studio](https://aistudio.google.com/docs/robotics-overview)
- [Gemini Robotics ER 2 playground](https://aistudio.google.com/prompts/new_chat?model=gemini-robotics-er-2-preview)
- [Gemini Robotics ER 2 quickstart notebook](https://colab.research.google.com/github/google-gemini/robotics-samples/blob/main/Getting%20Started/gemini_robotics_er.ipynb)
- [Google DeepMind: Gemini Robotics ER](https://deepmind.google/models/gemini-robotics/embodied-reasoning/)
- [Check your Gemini API project’s rate limits](https://aistudio.google.com/rate-limit)
# Grounding Vision-Language Models in the Physical World

**Hands-On Pick-and-Place with Gemini Robotics ER 2**  
Presented by Hyung-Taik Choi on **November 28, 2026**, at [APAC AI for Science DevFest 2026](https://gdgaiforscience.github.io/devfest-program/#hyung-taik-choi).

This repository contains the notebook and slides from the workshop. In Google Colab, you’ll use a simulated Franka Panda arm to explore **grounding**: connecting a natural-language instruction to a location in a camera image. Gemini Robotics ER 2 proposes where to pick and place; a separate scripted controller moves the arm in PyBullet. The simulator checks whether the block actually lands in the tray. A correct prediction and a successful pick-and-place are two different results.

## Run the notebook

1. [Open the workshop notebook in Google Colab](https://colab.research.google.com/github/htcrefactor/APAC-GDG-DevFest-Hands-On/blob/main/Gemini_ER2_Pick_Place_Workshop.ipynb). A **CPU runtime** is enough. No physical robot, GPU, ROS 2, or MoveIt is required.
2. Run the setup cells in **§1**, then choose a mode in **§2** before running that cell:
   - **No API key:** Uncheck the live API option (`USE_LIVE_API`) and run §2. This is a scripted rehearsal with **zero API calls**, not a test of model accuracy.
   - **Live Gemini Robotics ER 2:** Add a Gemini API key as a Colab Secret named `GEMINI_API_KEY` and enable notebook access to that secret. Check the live API option and run §2. Use a project with access to the model. Calls count toward your project’s quota and may incur charges. Never paste the key into a notebook cell.
3. Run **§3–8** in order. Start with pick-and-place, then move the block and compare a stale prediction with one from a fresh image. Finally, compare one camera view with two on a partially occluded target.

Sections 9–10 and the appendices are optional. They cover comparing thinking levels, changing a visual reference, triangulation, and a bounded tool-orchestration demo in simulation.

## What’s in this repository

| File | What it contains |
| --- | --- |
| [Workshop notebook](Gemini_ER2_Pick_Place_Workshop.ipynb) | Runnable Colab exercises, simulator setup, and troubleshooting |
| [Workshop slides (PDF)](DevFest_2026_Gemini_Robotics_ER2_Slides.pdf) | Presentation slides on Gemini Robotics, the hands-on walkthrough, and the debrief |

## Useful links

- [Franka pick-and-place demo in Google AI Studio](https://aistudio.google.com/apps/bundled/robotics_franka_pick_and_place)
- [Gemini Robotics ER overview in Google AI Studio](https://aistudio.google.com/docs/robotics-overview)
- [Gemini Robotics ER 2 playground](https://aistudio.google.com/prompts/new_chat?model=gemini-robotics-er-2-preview)
- [Gemini Robotics ER 2 quickstart notebook](https://colab.research.google.com/github/google-gemini/robotics-samples/blob/main/Getting%20Started/gemini_robotics_er.ipynb)
- [Google DeepMind: Gemini Robotics ER](https://deepmind.google/models/gemini-robotics/embodied-reasoning/)
- [Check your Gemini API project’s rate limits](https://aistudio.google.com/rate-limit)
- [GDG AI for Scicence](https://sites.google.com/view/aiforscience/)
