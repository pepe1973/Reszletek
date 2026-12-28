```jsx
// LegoFigures.jsx
import { useEffect, useState } from 'react';
import './LegoFigures.css';

const LegoFigures = () => {
    // Lego-figurák lekérése szerverről...
    // Valutaátváltás...
    // Nyelvváltás...
    // Drágábbra szűrés...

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
                    <div className="figures-kontener">
                        {legoFigures.map((figure) => (
                            <div
                                key={figure._id}
                                className="lego-figure-kontener">
                                <h3>{figure.magyarNev}</h3>
                                {penznem === 'forint' ? (
                                    <p>Ár: {figure.ar} Ft</p>
                                ) : (
                                    <p>Ár: {(figure.ar / 377).toFixed(2)} &euro;</p>
                                )}
                                <div className="kep-kontener">
                                    <img
                                        src={`/images/${figure.kep}`}
                                        alt={figure.magyarNev}
                                    />
                                </div>
                                <p>{figure.magyarMegjegyzes}</p>
                            </div>
                        ))}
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
                    <div className="figures-kontener">
                        {legoFigures.map((figure) => (
                            <div
                                key={figure._id}
                                className="lego-figure-kontener">
                                <h3>{figure.angolNev}</h3>
                                {penznem === 'forint' ? (
                                    <p>Price: {figure.ar} Ft</p>
                                ) : (
                                    <p>Price: {(figure.ar / 377).toFixed(2)} &euro;</p>
                                )}
                                <div className="kep-kontener">
                                    <img
                                        src={`/images/${figure.kep}`}
                                        alt={figure.angolNev}
                                    />
                                </div>
                                <p>{figure.angolMegjegyzes}</p>
                            </div>
                        ))}
                    </div>
                </>
            )}
        </div>
    );
};
```
