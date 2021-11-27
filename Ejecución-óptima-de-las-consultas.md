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

## Función para encontrar los "K" elementos más cercanos a la consulta "q"
```python
def searchKNN(q,k):
    priority_queue = PriorityQueue()
    q = queryParser(q)
    q_norm = norm(q)
    for tweet_id in tweets_dict:
        doc = tweets_dict[tweet_id][1]
        doc_norm = tweets_dict[tweet_id][2]
        cosine_val = cosine(q,q_norm,doc,doc_norm)
        if (priority_queue.qsize() < k):
            priority_queue.put((cosine_val,tweet_id))
        else:
            top_prio = priority_queue.get()
            if (cosine_val > top_prio[0]):
                priority_queue.put((cosine_val,tweet_id))
            else:
                 priority_queue.put(top_prio)
    result = [0] * k
    i = k -1
    while not priority_queue.empty():
        data = priority_queue.get()
        result[i] = data
        i -= 1
    return result
```
