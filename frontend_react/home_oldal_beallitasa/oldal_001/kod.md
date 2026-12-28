![kep_001.png](../kepek/kep_001.png)

Home.css

```css
.home-kontener {
    margin: auto;
    padding: 2em;
    width: 80%;

    h1 {
        margin-bottom: 4em;
        text-align: center;
    }

    .home-lego-figures {
        display: flex;
        flex-direction: row;
        justify-content: space-between;
    }

    .home-lego-figure:nth-child(1) {
        transform: rotate(-20deg);

        p {
            text-align: center;
        }
    }

    .home-lego-figure:nth-child(2) {
        transform: rotate(20deg);

        p {
            text-align: center;
        }
    }
}

@media screen and (max-width: 1200px) {
    .home-kontener {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        padding: 0em;
        width: 100%;

        h1 {
            margin-bottom: 1em;
        }

        .home-lego-figures {
            display: flex;
            flex-direction: column;
        }

        .home-lego-figure:nth-child(1) {
            transform: rotate(0deg);
        }

        .home-lego-figure:nth-child(2) {
            transform: rotate(0deg);
        }
    }
}
```

![kep_002.png](../kepek/kep_002.png) <br />
![kep_003.png](../kepek/kep_003.png) <br />
