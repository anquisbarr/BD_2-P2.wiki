# Funciones para la ejecución óptima de las consultas

## Ruta de la respuesta a la consulta
Ruta en el servidor para mostrar la respuesta a la consulta. Realizamos la verificación de si fue enviado un método ```POST``` desde nuestro front y obetenemos la query junto con el valor de ```k```. Luego creamos una variable data que almacene la respuesta de la función ```retrieve_tweets``` y leemos el json que esta genera. El siguiente paso es retornar nuestro front con los ```k``` tweets más cercanos encontrados.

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