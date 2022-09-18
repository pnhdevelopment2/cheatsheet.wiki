## React Search form

App.js
```
import React, { Component } from 'react';
import { BrowserRouter as Router, Route, Link, Switch } from "react-router-dom";

import Home from './Home';
import Search from './Search';

class App extends Component {
  render() {
    return (
      <Router>
        <Switch>
          <Route exact path="/" component={Home} />
          <Route exact path="/search" component={Search} />
        </Switch>
      </Router>
    );
  }
}

export default App;
```

Home.js
```
import React, { Component } from 'react';

class Home extends Component {

  constructor(props) {
    super(props);

  }

  componentDidMount(){
  }

  handleSubmit(e){
    e.preventDefault();
    this.props.history.push({
      pathname: '/search',
      search: '?q=' + e.target.querySelector('input').value
    });

    console.log(e.target.querySelector('input').value);
  }

  render() {
      return (
        <div>
          Home
          <form className="form-inline my-2 my-lg-0 ml-auto" onSubmit={this.handleSubmit.bind(this)}>
            <input
              className="form-control mr-sm-2"
              type="search"
              placeholder="Search"
              name="q" />
            <button className="btn btn-outline-primary my-2 my-sm-0" type="submit">Search</button>
          </form>
        </div>
      );
  }

}

export default Home;
```

Search.js
```
import queryString from 'query-string'
import React, { Component } from 'react';

class Search extends Component {

  constructor(props) {
    super(props);

    this.state = {
      q: null
    };

  }

  componentDidMount() {
    const values = queryString.parse(this.props.location.search);

    this.setState({
      q: values.q
    });

  }

  render() {
    
    const { q } = this.state;
    console.log(q);

      return (
        <div>
          Search for {q}
        </div>
      );
  }


}

export default Search;
```

However, if you have a search form in the header, you'll need an arragement like this:

App.js
```
import React, { Component, Fragment } from 'react';
import { BrowserRouter as Router, Route, Link, Switch } from "react-router-dom";

import Header from './Header';
import Home from './Home';
import Search from './Search';


class App extends Component {
  render() {
    return (
      <Router>
        <React.Fragment>
          <Header />
          <Switch>
            <Route exact path="/" component={Home} />
            <Route exact path="/search" component={Search} />
          </Switch>
        </React.Fragment>
      </Router>
    );
  }
}

export default App;
```

Home.js
```
import React, { Component } from 'react';

class Home extends Component {

  constructor(props) {
    super(props);

  }

  render() {
      return (
        <div>
          Home
        </div>
      );
  }

}

export default Home;
```

Header.js
```
import React, { Component } from 'react';
import { withRouter } from "react-router-dom";


class Header extends Component {

  handleSubmit(e){
    e.preventDefault();
    this.props.history.push({
      pathname: '/search',
      search: '?q=' + e.target.querySelector('input').value
    });

    console.log(e.target.querySelector('input').value);
  }


  render() {
    return (
      <div>
        Header
        <form className="form-inline my-2 my-lg-0 ml-auto" onSubmit={this.handleSubmit.bind(this)}>
            <input
              className="form-control mr-sm-2"
              type="search"
              placeholder="Search"
              name="q" />
            <button className="btn btn-outline-primary my-2 my-sm-0" type="submit">Search</button>
          </form>
      </div>
    );
  }
}

export default withRouter(Header);
```

Search.js
```
import queryString from 'query-string'

import React, { Component } from 'react';


class Search extends Component {

  constructor(props) {
    super(props);

    this.state = {
      q: null
    };

  }

  componentDidMount(){
    this.setState({
      q: queryString.parse(this.props.location.search).q
    });
  }

  componentDidUpdate(nextProps){
    if (nextProps.location !== this.props.location) {
      this.setState({
        q: queryString.parse(this.props.location.search).q
      });
    }
  }

  render() {
    const { q } = this.state;
      return (
        <div>
          <h1>Search results for {q} </h1>
        </div>
      );
  }
}
export default Search;
```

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

- See https://reactjs.org/docs/context.html

## Redux

- https://redux.js.org/introduction/getting-started
- https://www.youtube.com/watch?v=1w-oQ-i1XB8
- https://www.youtube.com/watch?v=mhqO-VL6U2I
- https://github.com/reduxjs/react-redux
- https://www.valentinog.com/blog/redux/
- https://redux-form.com/8.1.0/docs/gettingstarted.md/
