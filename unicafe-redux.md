```react
import React from 'react'
import ReactDOM from 'react-dom'

const Statistiikka = () => {
  const palautteita = 0

  if (palautteita === 0) {
    return (
      <div>
        <h2>stataistiikka</h2>
        <div>ei yhtään palautetta annettu</div>
      </div>
    )
  }

  return (
    <div>
      <h2>statistiikka</h2>
      <table>

        <tr>
          <td>hyvä</td>
          <td></td>
        </tr>
        <tr>
          <td>neutraali</td>
          <td></td>
        </tr>
        <tr>
          <td>huono</td>
          <td></td>
        </tr>
        <tr>
          <td>keskiarvo</td>
          <td></td>
        </tr>
        <tr>
          <td>positiivisia</td>
          <td></td>
        </tr>
      </table>

      <button>nollaa tilasto</button>
    </div >
  )
}

class App extends React.Component {
  klik = (nappi) => () => {

  }

  render() {
    return (
      <div>
        <h2>anna palautetta</h2>
        <button onClick={this.klik('good')}>hyvä</button>
        <button onClick={this.klik('ok')}>neutraali</button>
        <button onClick={this.klik('bad')}>huono</button>
        <Statistiikka />
      </div>
    )
  }
}

ReactDOM.render(<App />, document.getElementById('root'));
```