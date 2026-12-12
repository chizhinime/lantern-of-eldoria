# Playable brief — The Lantern of Eldoria

- Platform: browser; desktop and mobile web
- Presentation: 2D side-view storybook adventure
- Engine: native Canvas 2D + HTML/CSS overlays; no physics or scene graph is needed for this small first slice
- Fantasy: restore a village's lost light by exploring a forgotten forest
- Player verbs: move, explore, collect, talk, choose, reach
- Challenge: find three light fragments while navigating the forest and locating the keeper and shrine
- Feedback: glowing fragment pickups, counter updates, dialogue, synthesized chime, changing objective
- Success: collect all three fragments and interact with the ancient shrine
- Failure: none in this gentle exploration slice; restart is available at any time
- Restart: Play again resets fragments and player position
- States: title → playing ↔ dialogue; playing ↔ paused; playing → won; restart → playing
- Accessibility: semantic HTML buttons, keyboard and touch controls, mute toggle, readable text, Escape pause, no autoplay audio
- Session target: 3–5 minutes

## Acceptance criteria

1. Start button enters play state.
2. Arrow/A-D movement changes player position and camera follows.
3. Three fragments can be collected once each; counter reaches 3/3.
4. Keeper and shrine interaction open readable dialogue.
5. Shrine cannot finish the story before all fragments are collected.
6. Shrine interaction after 3/3 enters win state.
7. Restart resets the run; pause stops movement; blur clears held keys.
8. Layout scales to mobile and touch controls are available.
