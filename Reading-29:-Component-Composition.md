### Routing
* To use react router ```import { Route } from 'react-router-dom';```
* By using Browser Router you no longer use an ```<a>``` tag but a ```<Link>``` tag instead.

### Component Composition - Logical
* In this format you send the child components raw data and let them render the output

* Here you send Results some data
```javascript
<Dashboard>
  <SearchForm handler={this.doTheSearch} />
  <Results data={this.state.results} />
</Dashboard>
```

* Then results uses that data to make a list
```javascript
<ul>
  {this.props.data.map( (item,i) => <li key={i}>{item}</li> );
</ul>

```

``` Component Composition - Using logic-less Children
* Used when children are pre-rendered and need to display them as a whole

