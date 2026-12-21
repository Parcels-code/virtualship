# Train the teacher

We're pleased that you've chosen to use VirtualShip in your teaching! This guide is designed to help you get started with the platform and make the most of its features in your classroom. It binds different parts of the documentation together as a central blueprint for implementing the VirtualShip Classroom in your teaching.

The instructions are currently tailored primarily for educators at partner instutions, as part of the [VirtualShip NKO Scale Up project](https://virtualship.parcels-code.org/blog/scaleup-grant). However, we welcome all educators to explore the guide and adapt it to their own teaching contexts. For more tailored support, please see the [Feedback & support](#feedback-support) section at the end of this guide!

For this guide, we will assume that you're familiar with the purpose and motivations for using VirtualShip. We will be going through all the practical steps to get you up and running.

```{important}
No matter how you choose to implement the VirtualShip Classroom, we ask that you **please ask your students to complete the end-of-course survey (see [below](#end-of-course-survey))** so that we can collect feedback on their experience with the VirtualShip Classroom.

This is really important for us to continue to research, evaluate and improve the VirtualShip Classroom! 🙂

We also ask that you **please share the VirtualShip Classroom [participant information sheet](../information_sheet.md)** with students (ideally before they start the course), so that they are aware of what it means to participate in the survey and how their data will be used and stored.
```

## Foreword

### Introduction

As a reminder, where we refer to the VirtualShip Classroom, we refer to the combination of three core pillars: the `VirtualShip` software, VR / 360° videos and the Open Education Resources. The VirtualShip Classroom is designed to be flexible, the different components interchangable and can be used in a variety of ways, from highly structured to more open-ended activities.

We discuss some example lesson plans [below](#lesson-plans), but we encourage you to adapt these to your own teaching context and learning objectives. We don't intend for the guidance to be rigid and we encourage you to think about the intended learning outcomes (ILOs) for your students and adapt the activities accoridingly.

### Our advice

In our experience, the most successful implementations of VirtualShip are those where the activities have a strong **narrative** ("You have been granted _ weeks of ship time!") and where students are given ample **freedom**, for example to choose their own research question, location and timing (perhaps from a selection of [case studies](../../../assignments/case_studies_virtualship.ipynb)).

```{note}
Check out evaluations of the VirtualShip Classroom in published paper(s) [here](https://virtualship.parcels-code.org/publications), for more information on the pedagogical approach!
```

That being said, the VirtualShip Classroom is a flexible platform and can be used in a variety of ways, from highly structured to more open-ended activities.

## Lesson plans

The 'core' implementation of the VirtualShip Classroom has traditionally followed a structure of:

1. Background lecture on observing the ocean and research methods
2. Introduction to the VirtualShip software (if applicable)
3. In-class tutorials and exercises
4. Assignment hand-in (presentation or article) and feedback.

::::{grid} 1
:gutter: 4
:padding: 2 2 0 0
:class-container: sd-text-center

````{grid-item-card} Lesson plans 📖
:shadow: md

Click here for more detail on all of these components and some example lesson plans (including links to lecture slides and more).

+++

```{button-ref} lesson_plans
:ref-type: doc
:color: secondary
:expand:

Lesson plans
```
````

::::

```{tip}
No matter how you choose to implement the VirtualShip Classroom, it may be useful to check out some case study [examples](../../../assignments/case_studies_virtualship.ipynb) of research questions and expeditions that students could undertake.
```

### Code of conduct

If students are to work in groups, we recommend that you ask students to read, complete and sign the [Code of Conduct](../../../assignments/Code_of_conduct.ipynb) before starting their VirtualShip expeditions. This is to ensure that students are aware of the expectations for their behaviour and conduct during the course, and to promote a positive and respectful learning environment.

### Adding the VR / 360° videos component

The example lesson plans referred to above suggest including the VR component in your teaching. This is not a requirement, but we do recommend it as it can enhance the learning experience and provide students with a more immersive understanding of the challenges of sea-based research.

All the videos, available on [YouTube](https://www.youtube.com/@VirtualShipClassroom), can be viewed on students' own devices using their mouse to view in 360° if on a laptop/desktop or by moving their devices if watching on a mobile device. However, if the facilities exist at your instition, or you have access to VR headsets, you could use videos in a full VR environment. For more advice on how to arrange this, please get in touch with the VirtualShip Team at [virtualship@uu.nl](mailto:virtualship.uu.nl).

<!-- TODO: probably better if we can provide more instruction, or link to instruction, here, e.g. the NIOZ Academy VR set up guide. -->

## Setting up a programming environment

```{tip}
As mentioned in the [Lesson plans section](lesson_plans.md), it is not necessary to use the `VirtualShip` software component as part of the VirtualShip Classroom. If this is the case, you can skip the next sections, and refer to the Open Education Resources mentioned in the relevant [example lesson plan](lesson_plans.md/#not-using-the-software).

❗️ Please do still ask students to complete the end-of-course survey (see [below](#end-of-course-survey)) though so that we can collect feedback on their experience with the VirtualShip Classroom.
```

There are broadly two ways to set up the `VirtualShip` software for teaching:

1. Each student uses a local installation of the software (on their own device), installed via a package manager such as `pip`, `conda` or `pixi`.
2. A software environment is pre-configured on a cloud-based platform/virtual machine.

Option 1) requires less preparation but can be more challenging for students to set up (especially if inexperienced) with frequent machine-dependent issues (and a lot of time spent on troubleshooting during lesson time!). Option 2) requires more preparation as the course convenor but is generally easier to support in-class, especially for larger groups. It also has the advantage that all students are working with the same resources, versions and infrastructure, which is beneficial for reproducibility and fairness.

```{important}
At present, for Option 2), we offer an _experimental_ pre-configured cloud-based environment solution via [GitHub Codespaces](https://github.com/features/codespaces) for both running VirtualShip simualtions and analysing the results. This is a central, free solution that we can support and maintain, but this approach also has some limitations. Namely, each student must sign up for a GitHub account and the monthly free tier is limited to, in effect, up to 60 hours of usage* (per student/GitHub account).

This will be sufficient for _most_ courses, but could be insufficient if your planned teaching activities are longer or more intensive. We continually monitor the optimum solution for distributing the VirtualShip software to whole classrooms in the most accessible way possible, and we are open to [feedback/advice](#feedback-support) on this.

**See the [Pre-configured environment (cloud based)](#option-2-pre-configured-environment-cloud-based) section below for more information on this option.**

*_Please note this value is accurate at the time of writing (2026). It may change subject to GitHub's policies._
```

```{note}
Students can analyse their results in the same GitHub Codespaces workspace, which comes with the necessary dependencies and packages pre-installed to perform preliminary analysis of their results along with example tutorial notebooks.

We also offer a [Binder workspace](https://mybinder.org/v2/gh/Parcels-code/virtualship-workspace/HEAD) for post-processing VirtualShip output files, which is a separate solution to the VirtualShip simulation workspace (GitHub Codespaces). See the [post-processing workspace section](#pre-configured-post-processing-workspace) later in this document for more information and why these are two separate solutions.
```

### Option 1) Local installation

#### Using Pixi (recommended)

```{note}
The instructions below use the [Pixi package manager](https://pixi.sh/latest/) to install the software. Students will need to install Pixi, see the [installation guide](https://pixi.sh/latest/installation/). Also, see [here](https://pixi.sh/latest/getting_started/) for a guide to getting started with Pixi.
```

After installing Pixi, students can install the `VirtualShip` software on their own devices by running the following in the command line:

```bash
# create a new folder for the project and move into it
mkdir virtualship
cd virtualship

# initialise a new Pixi project
pixi init

# add virtualship to the project
pixi add virtualship

# activate the environment
pixi shell
```

This creates a Pixi project in the `virtualship` folder with the latest version of the `VirtualShip` software installed. Students can then run the software from the command line in this environment. To use it again later, they should run `pixi shell` from the same folder.

#### Using Conda

If for some reason installation with Pixi is not possible, students can alternatively install the `VirtualShip` software on their own devices using `conda` from the command line:

```bash
# create a new conda environment called 'virtualship' and install the software from the conda-forge channel
conda create -n virtualship -c conda-forge virtualship

# activate the environment
conda activate virtualship
```

This creates an environment named `virtualship` with the latest version of the `VirtualShip` software installed. Students can then run the software from the command line in this environment.

```{tip}
If you have access to a computer lab, you may also consider installing the software on the those machines. This is similar to a local installation but can bring similar benefits to a cloud-based environment (i.e. the environment is prepared ahead of the lesson, each student has the same resources), but with less flexibility for students to work from home or on their own devices.
```

### Option 2) Pre-configured environment (cloud based)

We provide a a pre-configured VirtualShip simulation environment via GitHub Codespaces. Here, students will have access to the `VirtualShip` software and all its dependencies, without having to install anything on their own devices. This is a cloud-based solution, so students will need an internet connection and a GitHub account.

Below we provide a set of instructions which can be distributed to students, for them to get set up on the VirtualShip Workspace.

```{nbgallery}

../../../tutorials/codespaces_guide.md

```

```{tip}
Please don't hesitate to [get in touch](#feedback-support) if you have any problems with this approach or require additional support.
```

#### A note on performance

```{important}

**The Codespaces option is beneficial for enabling more users to access the software, but it is not without its limitations.**

Being a free service, the environments are limited in terms of compute resources and monthly usage. This is particularly relevant for instruments that move and/or sample in full lat/lon/depth space across time, such as Argo Floats and CTDs. These require large datasets from Copernicus Marine to be streamed and processed, which can be computationally intensive. This is to the point that we have observed that Codespaces can run out of RAM and crash when run on the standard configuration (2 cores, 8GB RAM) with an especially intensive expedition (e.g. many waypoints and multiple Argo Float/CTD deployments spread far apart).

For this reason, we highlight/recommend the following when using Codespaces for VirtualShip:

- Deploying Argo Floats or CTDs at waypoints which are far apart in space and/or time will require more RAM than deploying them at waypoints which are closer together.
  - If experiencing issues with the Codespaces environment terminating during simualtion, consider reducing the number of waypoints and/or the distance between waypoints.
  - Note, you can likely keep less intensive instruments (e.g. Drifters, ADCP) running at more distant waypoints. The software will recognise that CTDs/Argo Floats are not being deployed at these waypoints and will not inflate the data retrieval for these instruments uncessarily in this case.
- The fallback option is to use select an environment with 4 cores and 16GB RAM when launching the Codespace. Instructions for doing so are provided in the Simulation Workspace Guide [above](#option-2-pre-configured-environment-cloud-based).
  - This will immediately allow more intensive simulations and should be considered if the standard configuration is insufficient.
  - However, please note, using a 4-core machine, instead of the standard 2-core, will halve the monthly free tier allowance of 60 real-life hours to 30 hours. Nonetheless, this should be sufficient for most courses.

```

#### Collaboration within groups

_[This section is under development]_

<!-- TODO: populate this area when have explored how to facilitate collaboration within groups on Codespaces -->
<!-- TODO: note it is also referred to in the codespaces_guide.md so may not be 100% necessarily to separately distribute it -->

```{nbgallery}

collaboration.md
```

## Sailing the ship

Now that the technical set up is complete, we are ready to start getting students going with using the `VirtualShip` software! 🚢 🥳

The general-purpose **Quickstart guide** below provides a minimal overview of the basic commands and workflow to get started with the software... perhaps useful for you as the course convenor to get a quick overview of the software.

However, for teaching applications we recommend distributing the student-focused **"Sail the ship" guide** below, which is designed to be more accessible and includes additional context and narrative elements for students.

```{nbgallery}

../../../quickstart.md
../../../assignments/sail_the_ship.md

```

### Reviewing Expedition proposals

The "Sail the ship" guide above is designed to be used in conjunction with a lesson plan similar to that presented in the [example lesson plans](lesson_plans.md) documentation. It relies on students having already chosen a research question, submitting a proposal and having it approved by their instructor/you.

Reviewing and approving the proposals is a good time to check that students have a realistic plan for their expedition, and we find it is beneficial to prescribe a maximum ship time limit (e.g. 3 weeks) to ensure that students are thinking about the practicalities of their research question and sampling strategy.

```{tip}
The ship time limit can not currently be set in the `VirtualShip` software, but you could enforce it as part of your assignment instructions.
```

### Additional resources used in the VirtualShip workflow

You will notice in the "Quickstart" and "Sail the Ship" guides that there are a number of additional resources that get used in the VirtualShip workflow. These include the:

- [Copernicus Marine Data Store](https://data.marine.copernicus.eu/).
  - This source of the oceanographic data used in VirtualShip (streamed under-the-hood in the `VirtualShip` software).
  - As mentioned in the guides, students will need to set up a _free_ account to access the data. We recommend asking students to do this ahead of time, to avoid delays during the lesson.
  - Users are prompted to enter their credentials when they first run the `VirtualShip` software, and the credentials are then stored for future use.
- [Marine Facilities Planning (MFP) tool](https://nioz.marinefacilitiesplanning.com/cruiselocationplanning#)
  - This tool is used to plan the expedition route and generate the coordinates for the VirtualShip protocol.
  - It is an authentic tool used by real-life oceanographers to plan their research expedtions, and is a good example of the type of software that students may encounter in their future careers.
  - There is no sign-up required to use the tool, but students may need some time to get familiar with it.
  - As mentioned in the guides, the `VirtualShip` software can ingest exported coordinate files straight from MFP.
  <!-- TODO: this guide should probably be updated to link to a Docs page, not an external document -->
  - Documentation on how to use the website can be found [here](https://surfdrive.surf.nl/files/index.php/s/84TFmsAAzcSD56F) or, alternatively, in [video](https://www.youtube.com/watch?v=yIpYX2xCvsM&list=PLE-LzO7kk1gLM74U4PLDh8RywYXmZcloz&ab_channel=VirtualShipClassroom) format.

### Simulating Real Life Challenges

You will notice mentions to "Real Life Challenges" (RLCs) in the "Quickstart" and "Sail the Ship" guides. These are a module in the `VirtualShip` software that can be used to simulate real-life challenges that oceanographers may encounter during their research expeditions. These include things like equipment failures, bad weather, and other unexpected events. They usually require active intervention from the students to resolve.

They are not 'bugs' and are instead a feature that can be used to teach students about the challenges of oceanographic research: that things rarely go to plan, the scheudle will probably have to adapted and that some contingency planning is required.

The RLCs can be configured by setting the difficulty level (`--difficulty-level`) parameter in the virtualship run command. It can be set to `“easy”` (no problems, default in the main software distribution), `“medium”` or `“hard”` (e.g. `virtualship run EXPEDITION_NAME --difficulty-level medium`).

For maximum authenticity, you can set `--difficulty-level hard`, which will scale the number of problems encountered by the complexity of the expedition (longer duration, more waypoints, more instruments will lead to more problems). `--difficulty-level medium` will limit the number of problems to a maximum of 2, regardless of the expedition complexity.

```{tip}
We can arrange that the default difficulty level is set to `medium` for your course, if you would like to use the RLCs in your teaching without having to ask students to add the `--difficulty-level` parameter themselves on each run. This can enhance immersivity as the RLCs appear more unexpected from the students' perspective. Please [get in touch](#feedback-support) if this is something you would like to do.
```

```{note}
It's possible that students will explore this VirtualShip documentation site and understand that they can disable the RLCs by setting `--difficulty-level easy`. If you would like to ensure that students must encounter the RLCs, we suggest making a discussion of how they dealt with these issues part of their assignment. Similar to the ship time limit mentioned [previously](#reviewing-expedition-proposals).
```

### VirtualShip output

Once the simulations have run, the VirtualShip output files will be available in the workspace. These are in `.parquet` format.

```{tip}
`VirtualShip` depends heavily on `Parcels` under-the-hood for simulating the instrument behaviours. As such, the VirtualShip output is built on `Parcels` output formats. See the `Parcels` [documentation](https://docs.oceanparcels.org/en/main/user_guide/getting_started/tutorial_output.html) for more information on how to work with the `.parquet` files.
```

VirtualShip does not provide explicit tooling for analysis, as this will be dependent on the specific learning objectives and research questions of the students. However, we provide a number of **example tutorials**, which provide sample code for simple first analysis of the VirtualShip output, for each instrument type:

```{nbgallery}

../../../tutorials/index.md

```

#### Pre-configured post-processing workspaces

Students have two pre-configured options for analysing their output. Both have all relevant dependencies pre-installed and the example [tutorials](../../../tutorials/index.md) directly available in the workspace. Using either is optional, but they are offered to make post-processing more accessible to students, with less time spent setting up their local environment.. However, students can also analyse their results locally if preferred.

- **GitHub Codespaces** (the same workspace used to run the simulations): The workspace includes a `tutorials` folder with the example notebooks. Students need to select the `venv` kernel when they first run an example jupyter notebook, and edit the notebook file paths to point to their own results. This option has more memory than Binder and saves students' work between sessions. The advantage is that students can run and analyse their Virtualship simulations in the same environment. However, analysis time counts towards the limited monthly Codespaces allowance. Instructions can be found in the [Simulation Workspace Guide above](#option-2-pre-configured-environment-cloud-based).

- **Binder**: We also host a separate VirtualShip [post-processing environment](https://mybinder.org/v2/gh/Parcels-code/virtualship-workspace/HEAD) via [Binder](https://mybinder.org/), which is a cloud-based JupyterLab environment. This can be used to run the example tutorials and any other analysis code that students may wish to write, without having to install anything on their own devices. It has no monthly usage limit and does not need creating an account, but it has limited RAM and non-persistent storage making it unsuitable for complex analyses or if students wish to save and return to their work.

```{note}
We made the decision to separate these two environments to minimise the amount of compute time on the Codespaces environment, which has a monthly limit per user.

The Binder environment does not have monthly quotas, but is not suitable for running the VirtualShip simulations themselves (low, inconsistent RAM allocation and non-persistent storage). Hence the need (for now at least 🤞) to have these as two separate environments.
```

See the "Post-processing Workspace" guide below for more information on how to use the Binder post-processing environment. This can also be distributed to students as part of your course.

<!-- TODO: this documentation needs to be written! -->

```{nbgallery}

../../../tutorials/binder_guide.md

```

## ❗️ End-of-course survey

We hope the VirtualShip Classroom has been a valuable addition to your teaching and that you and your students have enjoyed the experience!

```{important}
We would be really grateful for your help in collecting feedback from your students on their experience with VirtualShip. This will help us to improve the platform, research its impact and to better understand how it is being used in different contexts.

Please distribute the following survey link to your students at the end of the course: [https://survey.uu.nl/jfe/form/SV_0OLu4lKYPyLhAxM](https://survey.uu.nl/jfe/form/SV_0OLu4lKYPyLhAxM).

Please also don't forget to share the [participant information sheet](../information_sheet.md) with your students, if you haven't done so already, so that they are aware of what it means to participate and how their data will be used and stored.

```

## Feedback & support

If you have any feedback on this guide, would like additional support or if you have suggestions for improvements, please reach out to us via our [GitHub issue tracker](https://github.com/Parcels-code/virtualship/issues) or by email: [virtualship@uu.nl](mailto:virtualship@uu.nl).

We are always happy to hear from educators and will do our best to support you in your teaching with VirtualShip!
