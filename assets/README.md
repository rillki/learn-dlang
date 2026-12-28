# Assets
All images used in the lessons live here, once. Lessons don't keep their own copies.

- `images/` - standalone pictures (`car_640.png`: lesson 11, `car_320.png`: lessons 12.1 and 12.2)
- `tictactoe/` - lesson 13
- `spritesheets/` - lessons 26+
- `slides/lessonN/` - lesson slides and diagrams. Slides 2-10 of lesson 29 are the same as in `slides/lesson28/`
- `img/` - thumbnails, banners and profile pictures

Dub projects are at `lesson#N - Title/project/`, so they load assets by relative path:

```d
LoadTexture("../../assets/images/car_640.png");
```

Run `dub` from inside the project folder, otherwise the path won't resolve.
When you copy a lesson to start a new one, the paths keep working as is.
