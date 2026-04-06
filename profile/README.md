# Cork

**A programming language for the Commodore 64.**

Write expressive, structured code with structs, scenes, message-passing syntax, fixed-point math, and inline sprite pixel art. The compiler handles 6510 assembly, memory layout, IRQ chains, and VIC-II register juggling — producing ready-to-run `.prg` binaries.

```
entry scene Demo {
    hardware {
        border: Color.black;
        background: Color.black;
    }

    sprite 0 ball {
        data: `
            . . . . . . . . . # # # # # # . . . . . . . . .
            . . . . . . . # # # # # # # # # # . . . . . . .
            . . . . . # # # # # # # # # # # # # # . . . . .
            . . . # # # # # # # # # # # # # # # # # # . . .
            . . # # # # # # # # # # # # # # # # # # # # . .
            . # # # # # # # # # # # # # # # # # # # # # # .
            . # # # # # # # # # # # # # # # # # # # # # # .
            . . # # # # # # # # # # # # # # # # # # # # . .
            . . . # # # # # # # # # # # # # # # # # # . . .
            . . . . . # # # # # # # # # # # # # # . . . . .
            . . . . . . . . . # # # # # # . . . . . . . . .
        `;
        x: 72; y: 55;
        color: Color.white;
    }

    sfixed velY = 0.0;
    sfixed gravity = 0.1;
    fixed ballY = 55.0;

    frame {
        velY += gravity;
        ballY += velY;

        if (ballY > 231.0) { ballY = 231.0; velY *= -0.7; }

        poke: 0xD001 value: ballY;

        if (joystick.port2.fire) { velY = -4.0; }
    }

    raster 100 { poke: 0xD020 value: 6; }
    raster 200 { poke: 0xD020 value: 0; }
}
```

### Repos

| | |
|:--|:--|
| **[cork](https://github.com/corklang/cork)** | Compiler, standard library, language spec, and 33 sample programs |
| **[cork-vscode](https://github.com/corklang/cork-vscode)** | VS Code extension — syntax highlighting, snippets, build-on-save, VICE integration |
