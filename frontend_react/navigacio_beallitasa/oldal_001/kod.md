![kep_001.png](../kepek/kep_001.png)

Navbar.css

```css
.navbar-kontener {
    background-color: blue;
    display: flex;
    gap: 1em;
    padding: 0.5em;
    width: 100%;

    a {
        color: white;
        cursor: pointer;
        text-decoration: none;
    }

    a.active {
        background-color: white;
        color: blue;
    }
}

@media screen and (max-width: 800px) {
    .navbar-kontener {
        background-color: green;

        a.active {
            color: green;
        }
    }
}
```

![kep_002.png](../kepek/kep_002.png) <br />
![kep_003.png](../kepek/kep_003.png) <br />
