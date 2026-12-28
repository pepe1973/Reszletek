```jsx
// LegoFigures.jsx
import { useEffect, useState } from 'react';
import './LegoFigures.css';

const LegoFigures = () => {
    // Lego-figurák lekérése szerverről...
    // Valutaátváltás...

    // Nyelvváltás
    const [nyelv, setNyelv] = useState('magyar');

    function nyelvValt(ny) {
        if (ny === 'magyar') {
            setNyelv('angol');
        } else {
            setNyelv('magyar');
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
