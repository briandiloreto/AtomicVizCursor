# AtomicViz Diagrams

Interactive diagrams you can explore. Ask the agent for a diagram of a system's architecture, its
dependencies, a data model, an org chart or a knowledge map, and AtomicViz lays it out automatically.
Collapse a box to roll up what is inside it, regroup the diagram from its outer groups down to every item,
focus on one item and what connects to it, or show clusters and cycles. Search, hide, hover for
descriptions, and export to SVG, PNG, Mermaid, PlantUML or Graphviz DOT.

This plugin connects Cursor to the hosted AtomicViz Diagrams MCP server at `https://atomicviz.com/mcp`.
It needs no sign-in and no API key.

## Tools

- `create_diagram` — draws a diagram from nodes, edges and optional groups.
- `open_diagram_file` — opens a shared AtomicViz diagram file (.atm), with the changes saved in it.

## Example prompts

- Diagram the architecture of a typical e-commerce platform, grouped by layer
- Map the dependencies between our services and show any cycles
- Draw an org chart for a small software company, grouped by team

## Links

- Overview: https://atomicviz.com/product-mcp-overview
- Issues: https://github.com/briandiloreto/AtomicViz/issues
- Privacy: https://atomicviz.com/privacy
- Terms: https://atomicviz.com/terms

## License

The files in this repository are licensed under the [MIT License](LICENSE). The AtomicViz name and logo
are not licensed under MIT. The AtomicViz Diagrams server is a hosted service and is not part of this
repository.
