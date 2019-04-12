## How to Force HTTPS and ensure routes are preserved on refresh

Insert the following lines of code in the .htaccess file:
```
RewriteEngine On
RewriteBase /
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . index.html [L]
```

IMPORTANT: If you have some existing code in your .htaccess, make sure that RewriteEngine On is not repeated twice. In case the line already exists, simply copy the rest of the code without it.



## Immutable state
In object-oriented and functional programming, an immutable object (unchangeable[1] object) is an object whose state cannot be modified after it is created. This is in contrast to a mutable object (changeable object), which can be modified after it is created. In some cases, an object is considered immutable even if some internally used attributes change, but the object's state appears unchanging from an external point of view.

## React Sticky Footer


App.js
```
import React, { Component } from 'react';
import logo from './logo.svg';
import './App.css';

import Header from './Header';
import Main from './Main';
import Footer from './Footer';


class App extends Component {
  render() {
    return (
      <div className="App Site">
          <div className="Site-content">
              <div className="App-header">
                <Header />
              </div>
              <div className="main">
                  <Main />
              </div>
          </div>
          <Footer />
      </div>
    );
  }
}

export default App;
```

App.css
```
html, body { 
    height: 100%; 
    margin: 0;
}

.Site {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}
.Site-content {
    flex: 1;
}
```

Main.js
```
import React, { Component } from 'react';

class Main extends Component {
  render() {
    return (
      <div>
        Main
      </div>
    );
  }
}

export default Main;
```

Footer.js
```
import React, { Component } from 'react';

class Footer extends Component {
  render() {
    return (
      <div>
        Footer
      </div>
    );
  }
}

export default Footer;
```

Header.js
```
import React, { Component } from 'react';

class Header extends Component {
  render() {
    return (
      <div>
        Header
      </div>
    );
  }
}

export default Header;
```



## Context API
* See https://reactjs.org/docs/context.html


## Redux
* https://redux.js.org/introduction/getting-started
* https://www.youtube.com/watch?v=1w-oQ-i1XB8
* https://www.youtube.com/watch?v=mhqO-VL6U2I
* https://github.com/reduxjs/react-redux
* https://www.valentinog.com/blog/redux/
* https://redux-form.com/8.1.0/docs/gettingstarted.md/