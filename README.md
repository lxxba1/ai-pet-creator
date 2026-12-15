# AI Pet Creator

## Introduction

A small tool project for creating Douyin co-raised sprite textures and 3D pets. The goal is to turn AI-generated images into texture-ready assets and run basic compliance checks before export, reducing rework.

> This project is at an early stage. It starts with this README and a documented creation workflow, and features will be added step by step.

## Features

- **Texture compliance checks**: Check artwork placement by UV region so important elements do not fall into unsuitable areas.
- **Seamless edges**: Check texture edge continuity to reduce visible seams.
- **1024 output**: Export at a consistent 1024 x 1024 size for downstream use.
- **Expression color management**: Organize expression areas and common colors to keep a character's palette consistent.
- **3D pet creation support**: Track character settings, color palettes, and texture versions for easier iteration.

## Usage

1. Prepare a reference image or an AI-generated image and decide on the character design and palette.
2. Check artwork placement by UV region and adjust the expression and key elements.
3. Check for seamless edges and organize expression colors.
4. Export the 1024 x 1024 texture and review it in preview before use.

## Roadmap

- Integrate the Grok API to assist with idea generation, prompts, and copywriting.
- Add batch checks and preview comparisons.
- Add example asset notes and usage documentation.
