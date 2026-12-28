![kep_001.png](../kepek/kep_001.png)

LegoFigures.css

```css
.lego-figures-kontener {
    align-items: center;
    display: flex;
    flex-direction: column;
    gap: 1em;
    margin: 1em auto;
    width: 80%;

    .szurok-kontener {
        display: flex;
        flex-direction: row;
        gap: 2em;

        .gombok-kontener {
            display: flex;
            flex-direction: row;
            gap: 2em;
        }
    }

    h1 {
        text-align: center;
    }

    button {
        padding: 5px;
    }
}

.figures-kontener {
    display: grid;
    gap: 2em;
    grid-template-columns: repeat(3, 1fr);
}

.lego-figure-kontener {
    align-items: center;
    display: flex;
    flex-direction: column;
    gap: 0.5em;

    h3 {
        height: 50px;
    }

    .kep-kontener {
        height: 300px;

        img {
            height: 100%;
        }
    }
}

@media screen and (max-width: 1200px) {
    .lego-figures-kontener {
        .figures-kontener {
            grid-template-columns: repeat(2, 1fr);

            h3 {
                height: 4em;
            }
        }
    }
}

@media screen and (max-width: 800px) {
    .lego-figures-kontener {
        .szurok-kontener {
            flex-direction: column;

            .gombok-kontener {
                justify-content: center;
            }

            input[type='number'] {
                font-size: 1.5em;
            }
        }

        .figures-kontener {
            grid-template-columns: repeat(1, 1fr);
        }
    }
}
```

![kep_002.png](../kepek/kep_002.png) <br />
![kep_003.png](../kepek/kep_003.png) <br />
![kep_004.png](../kepek/kep_004.png) <br />
