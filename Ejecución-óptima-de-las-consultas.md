# Funciones para la ejecución óptima de las consultas

## Ruta de la respuesta a la consulta
Para mostrar los resultados primero realizamos la verificación de si fue enviado un método ```POST``` desde nuestro front y obetenemos la query junto con el valor de ```k```. Luego creamos una variable data que almacene la respuesta de la función ```retrieve_tweets``` y leemos el json que esta genera. El siguiente paso es retornar nuestro front con los ```k``` tweets más cercanos encontrados.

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

## Funciones para calcular la distancia y la normal
```python
def cosine(q, q_norm, doc, doc_norm):
    dot = float(0)
    for term_id in q:
        if (term_id in doc):
            dot += q[term_id] * doc[term_id]
    return dot/(q_norm*doc_norm)

def norm(tweet_list):
    val = np.array(list(tweet_list.values()))
    return np.linalg.norm(val)
```



## Funciones
