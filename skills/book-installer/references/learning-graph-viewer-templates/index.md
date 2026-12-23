---
title: Learning Graph Viewer
description: Interactive learning graph viewer that lets users explore all concepts in the course and how they are related. Used by AI to recommend personalized learning paths.
hide:
  - toc
---

# Learning Graph Viewer

[Open Learning Graph Viewer Fullscreen](./main.html){ .md-button .md-button--primary }

<iframe src="./main.html" width="100%" height="600px" title="Learning Graph Viewer"></iframe>

This interactive viewer allows you to explore the learning graph for this course.

## Features

- **Search**: Type in the search box to find specific concepts
- **Category Filtering**: Use checkboxes to show/hide concept categories
- **Interactive Navigation**: Click and drag to explore, scroll to zoom
- **Statistics**: View real-time counts of visible nodes and edges

## Using the Viewer

1. **Search for Concepts**: Start typing in the search box to find concepts. Click on a result to focus on that node.

2. **Filter by Category**: Use the category checkboxes in the sidebar to show or hide groups of related concepts. Use "Check All" or "Uncheck All" for bulk operations.

3. **Navigate the Graph**:

    - Drag to pan around the graph
    - Scroll to zoom in and out
    - Click on a node to select it and highlight its connections
    - Click the hamburger menu to collapse or expand the sidebar

4. **View Statistics**: The sidebar shows counts of visible nodes, edges, and foundational concepts.

## Graph Structure

- **Foundational Concepts**: Prerequisites with no dependencies
- **Advanced Concepts**: Topics that build on multiple prerequisites
- **Edges**: Arrows point from a concept to its prerequisites

The graph uses a force-directed layout that positions related concepts near each other.
