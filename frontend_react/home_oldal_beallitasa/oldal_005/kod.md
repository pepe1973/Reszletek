```jsx
// Home.jsx
import albus from '/images/albus-dumbledore.jpg';
import molly from '/images/molly-weasley.jpg';
import './Home.css';

const Home = () => {
    return (
        <div className="home-kontener">
            <h1>Üdvözlünk az oldalunkon!</h1>
            <div className="home-lego-figures">
                <div className="home-lego-figure">
                    <img
                        src={albus}
                        alt="kep"
                    />
                    <p>Albus Dumbledore</p>
                </div>
                <div className="home-lego-figure">
                    <img
                        src={molly}
                        alt="kep"
                    />
                    <p>Molly Weasley</p>
                </div>
            </div>
        </div>
    );
};

export default Home;
```
