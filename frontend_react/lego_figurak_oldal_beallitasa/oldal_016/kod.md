```jsx
// LegoFigures.jsx
import { useEffect, useState } from 'react';
import './LegoFigures.css';

const LegoFigures = () => {
    // Lego-figurák lekérése szerverről...
    // Valutaátváltás...
    // Nyelvváltás...

    // Drágábbra szűrés
    const [ar, setAr] = useState(0);

    async function szures() {
        try {
            const response = await fetch(`http://localhost:3600/api/frontend-lego-szures/${ar}`);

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
    }

    return (
        <div className="lego-figures-kontener">
            {nyelv === 'magyar' ? (
                <>
                    <h1>Lego Figurák</h1>
                    <div className="szurok-kontener">
                        <div className="gombok-kontener">
                            {penznem === 'forint' ? (
                                <button onClick={() => atvalt('forint')}>Ár euróban</button>
                            ) : (
                                <button onClick={() => atvalt('euro')}>Ár forintban</button>
                            )}
                            <button onClick={() => nyelvValt('magyar')}>Angol</button>
                        </div>
                        <input
                            type="number"
                            id="nagyobb"
                            onChange={(e) => setAr(e.target.value)}
                        />
                        <button onClick={szures}>Drágább figurák</button>
                    </div>
                </>
            ) : (
                <>
                    <h1>Lego Figures</h1>
                    <div className="szurok-kontener">
                        <div className="gombok-kontener">
                            {penznem === 'forint' ? (
                                <button onClick={() => atvalt('forint')}>Price in euro</button>
                            ) : (
                                <button onClick={() => atvalt('euro')}>Price in forint</button>
                            )}
                            <button onClick={() => nyelvValt('angol')}>Hungarian</button>
                        </div>
                    </div>
                </>
            )}
        </div>
    );
};
```
