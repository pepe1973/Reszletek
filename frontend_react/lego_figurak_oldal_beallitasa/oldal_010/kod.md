```jsx
// LegoFigures.jsx
import { useEffect, useState } from 'react';
import './LegoFigures.css';

const LegoFigures = () => {
    // Lego-figurák lekérése szerverről...
    const [legoFigures, setLegoFigures] = useState([]);

    useEffect(() => {
        const adatlekerAdatbazisbol = async () => {
            try {
                const response = await fetch('http://localhost:3600/api/frontend-lego-leker');

                const valasz = await response.json();

                if (response.ok) {
                    const legoFigurak = valasz.legoFigurak;
                    setLegoFigures(legoFigurak);
                } else {
                    throw new Error(valasz.msg);
                }
            } catch (error) {
                console.error(`Adatlekérés hiba: ${error.message}`);
            }
        };

        adatlekerAdatbazisbol();
    }, []);

    return (
        <div className="lego-figures-kontener">
            {nyelv === 'magyar' ? (
                <>
                    <h1>Lego Figurák</h1>
                </>
            ) : (
                <>
                    <h1>Lego Figures</h1>
                </>
            )}
        </div>
    );
};
```
