# Funciones para la ejecución óptima de las consultas

## 

```python
@app.route('/consulta', methods=['POST'])
def SearchQuery():
    if request.method == 'POST':
        query = request.form['query']
        k = request.form['tweets']
        valor_k = int(k)
        data = retrieve_tweets(query, valor_k)
        data = json.loads(data)
        return render_template('index.html', consultas = data)
```