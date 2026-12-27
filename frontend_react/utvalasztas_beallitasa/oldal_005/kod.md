```jsx
// Navbar.jsx
import { NavLink } from 'react-router-dom';
import './Navbar.css';

const Navbar = () => {
    return (
        <div className="navbar-kontener">
            <NavLink to="/">Főoldal</NavLink>
            <NavLink to="/lego-figures">Lego Figurák</NavLink>
        </div>
    );
};

export default Navbar;
```
