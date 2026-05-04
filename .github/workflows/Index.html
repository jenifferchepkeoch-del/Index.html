import { useState, useEffect } from 'react';
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer } from 'recharts';

function App() {
  const [balance, setBalance] = useState(10000); // $10k demo money
  const [price, setPrice] = useState(0);
  const [position, setPosition] = useState(0); // shares held
  const [history, setHistory] = useState([]);

  // Fetch live EUR/USD price from your backend
  useEffect(() => {
    const ws = new WebSocket('ws://localhost:8080');
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      setPrice(data.price);
      setHistory(prev => [...prev.slice(-50), { time: new Date().toLocaleTimeString(), price: data.price }]);
    };
    return () => ws.close();
  }, []);

  const buy = () => {
    if (balance >= price) {
      setBalance(b => b - price);
      setPosition(p => p + 1);
    }
  };

  const sell = () => {
    if (position > 0) {
      setBalance(b => b + price);
      setPosition(p => p - 1);
    }
  };

  const equity = balance + position * price;

  return (
    <div style={{ padding: 20, fontFamily: 'Arial' }}>
      <h1>Kenneth's Trading Terminal</h1>
      <h2>EUR/USD: ${price.toFixed(5)}</h2>
      <h3>Demo Balance: ${balance.toFixed(2)} | Position: {position} | Equity: ${equity.toFixed(2)}</h3>
      
      <button onClick={buy} disabled={balance < price}>Buy</button>
      <button onClick={sell} disabled={position === 0}>Sell</button>

      <ResponsiveContainer width="100%" height={300}>
        <LineChart data={history}>
          <XAxis dataKey="time" />
          <YAxis domain={['dataMin', 'dataMax']} />
          <Tooltip />
          <Line type="monotone" dataKey="price" stroke="#8884d8" dot={false} />
        </LineChart>
      </ResponsiveContainer>
      
      <p style={{marginTop: 20, color: 'gray'}}>
        This is a demo account. No real money is traded. Prices from Alpha Vantage.
      </p>
    </div>
  );
}

export default App;
