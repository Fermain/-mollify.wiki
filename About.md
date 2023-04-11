## What is Mollify?

Mollify is a free and open source (FOSS) learning management system (LMS) created by teachers and students of Noroff vocational college in Norway. Mollify is intended for use by any educational institution without license. Mollify is currently under active development.

Mollify does not manage or control access with authentication and does not store data on students. Mollify is designed to work in concert with an existing identification system, or more simply, to provide open access to content.

## The Problem

The modern marketplace for LMS products is dominated by ageing proprietary technology. Institutions have few options to choose from, and these often take control over content away from content authors themselves. Exporting or migrating content can be a significant challenge if these products do not adhere to open data standards. Finally, the user experience of both managing and consuming content can be lacking.

## The Solution

Mollify aims to provide a solution to these problems by focusing on simplicity, openness, ease of use, and compatibility.

### Simplicity

> Simplify, then add lightness
> - Colin Chapman

At the heart of Mollify lies design decisions made by the top software engineers of our time. Routing, front-end rendering and API dialog is facilitated using Sveltekit. Version control, syncing and reviews are managed using Git and by extension, GitLab.

The Mollify project aims to produce an LMS that anyone can extend, adapt or refine to meet their specialist needs. This aim extends to the process of creating, editing and approving changes to a corpus of writing.

### Openness

> Share openly, innovate together
> - Tim Berners Lee

While proprietary systems may be the most profitable, they cannot provide the largest utility to the largest number of students or teachers. Mollify is built in the open by volunteers who believe education should be extended as far and wide as possible at the lowest cost for the greatest effect.

### Ease of Use

> Don't make me think
> - Steve Krug

Conceptualising, planning, writing, editing and reviewing academic content is already a challenging task for the most capable individuals. The skills required to create effective content are quite different from the skills required to manage a digital content system. At no point should technology stand in the way of good content, and this is true for all stages of the process.

Mollify is designed with the principle that the author or editor working on content should be both well-equipped and flexible to work on content in a way that they see fit. Mollify provides two approaches to working on content:

1. Git flow, for those already familiar with using version control software
2. Mollify flow, for those who are more comfortable with a UI version control tool

This principle applies to the student too, the process of consuming, engaging with and understanding content should be as free from technical friction as possible.

### Compatibility

> Interoperability is the key to unlocking innovation.
> - Mitchell Baker

Mollify uses open standards for all aspects of its construction. This design choice allows for maximum interoperability with other systems and protects against vendor lock-in. Content created with Mollify can be used within any system powered by markdown.

## Architecture

### Filesystem

Mollify uses a simple flat file hierarchy to store content files:

```
/programme-name/course-name/module-name/lesson-name/+page.md
```

Markdown files have a one-to-one relationship with routing, where `+page.md` is rendered into `index.html` for the end user. Sveltekit routing conventions govern the file structure.

### Submodules

Courses are tracked individually in their own repository, allowing for sharing and portability between programmes. For example, an `Introduction to Git` may be used in more than one programme - when an update is made to the course, these changes reflect in both programmes.

A programme is, therefore, simply a repository containing course submodules.

### Metadata

Metadata is stored as `frontmatter` in `YAML`:

```yaml
title: Introduction to Git
slug: introduction-to-git
lessons:
- Overview
- Version Control
- Git Basics
- Collaborating with Git
- Hosted Git
```

Frontmatter is used to track:
- Lesson, module, course or programme names
- Child lessons or modules
- Lesson tags
- Course prerequisites

## Command Line Interface

Mollify offers a simple CLI to help with the following tasks:
- Creating new entities (Lesson, Module, Course, Programme, Institution)
- Migrating existing content (example.md => example/+page.md)

Example usage:
```bash
mollify create course "Git"
mollify edit course "Git"
# You are now editing the course "Git"
mollify create module "Introduction to Git"
mollify edit module "Introduction to Git"
# You are now editing the module "Introduction to Git" within the course "Git"
mollify create lesson "Overview"
```

The commands above create the following files:

```
/programme-name/git/+page.md
/programme-name/git/introduction-to-git/+page.md
/programme-name/git/introduction-to-git/overview/+page.md
```

The content itself can be edited with any markdown-compatible editor or using Mollify Flow.

## Machine Learning

Given the rapid pace of innovation within machine learning, particularly Large Language Models (LLM) - Mollify aims to incorporate these tools into an intuitive workflow. Planned features include:

- AI assistance with content authoring, editing, proofreading and review
- AI assistance for students with their course material, dynamic assessment etc
- Training an open-source LLM using lesson content to create a content-aware agent