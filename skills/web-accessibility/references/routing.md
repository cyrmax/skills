# Routing

Choose semantic and interaction requirements independently of the framework. Use the existing stack and its documented APIs to implement them. Do not assume that a library advertising accessibility has implemented every relevant behavior correctly.

- Browser behavior: WHATWG HTML, listed in the [primary source index](source-index.md).
- ARIA roles and interaction patterns: WAI-ARIA and APG, listed in the [primary source index](source-index.md).
- If the task depends on how a screen reader reads or navigates, or how the platform exposes the interface to it: `screen-reader-fundamentals` when available. Routine web semantics and keyboard behavior can be handled here.
- If a browser hosts a terminal, use web guidance for the HTML controls and DOM accessibility behavior. For terminal text, character cells, ANSI rendering, or terminal cursor behavior, use `tui-accessibility` when available. Use both only when the task crosses those layers.
- Framework and library implementation: the project's existing skills, conventions, and official documentation when needed.

Do not load unrelated skills, fetch external repositories, or delegate work just to satisfy this reference. Read only the material needed for the task. The bundled skills require no additional skill collection.
