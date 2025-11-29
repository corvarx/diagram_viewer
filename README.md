# Mermaid Diagram Viewer

A web-based Mermaid diagram viewer with interactive pan, zoom, and export capabilities.

## Features

- **Mermaid Rendering**: Renders Mermaid diagram syntax into beautiful diagrams
- **Interactive Controls**:
  - Pan: Click and drag to move the diagram around
  - Zoom: Use zoom buttons or mouse wheel to zoom in/out
  - Reset: Reset view to default position and zoom
- **Export to PNG**: Export your diagrams as high-quality PNG images
- **Live Preview**: Renders diagrams in real-time

## Installation

```bash
npm install
```

## Usage

1. Start the server:
```bash
npm start
```

2. Open your browser and navigate to:
```
http://localhost:3000
```

3. Enter your Mermaid diagram syntax in the input panel
4. Click "Render Diagram" or press Ctrl+Enter (Cmd+Enter on Mac)
5. Use the controls to zoom, pan, and export your diagram

## Supported Diagram Types

The viewer supports all Mermaid diagram types, including:

- Flowcharts
- Sequence diagrams
- Class diagrams
- State diagrams
- Entity Relationship diagrams
- Gantt charts
- Pie charts
- And more!

## Keyboard Shortcuts

- **Ctrl+Enter** (Cmd+Enter on Mac): Render diagram
- **Mouse Wheel**: Zoom in/out

## Example Diagrams

### Flowchart
```
graph TD
    A[Start] --> B{Is it working?}
    B -->|Yes| C[Great!]
    B -->|No| D[Debug]
    D --> B
    C --> E[End]
```

### Sequence Diagram
```
sequenceDiagram
    Alice->>John: Hello John!
    John-->>Alice: Great to hear from you!
```

### Class Diagram
```
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    class Duck{
        +String beakColor
        +swim()
    }
```

## Technologies Used

- **Mermaid.js**: Diagram rendering
- **Panzoom**: Pan and zoom functionality
- **html2canvas**: PNG export
- **Express**: Web server
