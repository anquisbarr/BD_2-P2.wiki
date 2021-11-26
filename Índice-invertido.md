Para la construcción del índice invertido hacemos el manejo de varios diccionarios que contenga rastro de los archivos con los ```tweet_id```,  diccionario de terminos, información de los tweets y por último un diccionario que almacena los términos y su ```DF``` respectivo.
```python
# Dictionaries
inverted_index = {}
terms_dict = {}
files_dict = {}
tweets_dict = {}
terms_df_dict = {}
```
Además de las variables usadas para todos los archivos traversados y tweets y/o términos recolectados.
```python3
# Variables
n_tweets = 0
n_terms = 0
```
En primer lugar, procedemos a recorrer la carpeta dónde se encuentra nuestros archivos ```JSON``` recolectados previamente. Luego procedemos a almacenar los ```id``` de cada archivo recorrido para luego recorrerlos independientemente donde se carga el archivo con la libreria ```json```. Para por consiguiente proceder a recorrer cada tweet del archivo ```JSON``` que este siendo traversado. En este se aumenta el contador de tweets encontrados, se procede a realizar el procesamiento de cada texto. Despues, actualizamos el diccionario de los tweets recolectados cómo índice el ```tweet_id``` con el siguiente campo ```[file_id,{},norm]``` donde se designa para almacenar el archivo donde se encuentra, el TF_IDF que será calculado más adelante y su norma que tambíen será calculado más adelante. 

Por otra parte, procederemos a calcular la frecuencia de cada termino y lo almaceramos en su diccionario respectivo. A su vez verificaremos que el termino se encuentre en el diccionario de terminos y almacenaremos su identificador e inicilizaremos el campo para el TF_IDF de los tweets. Por último, iremos agregando los términos al índice invertido teniendo como índice el identificador del término agregando lo siguiente ```{tweet_id: freq}```. 

```python3
# Building inverted index with every JSON file
for json_file in json_folder:
    file_id = len(files_dict)
    files_dict[file_id] = json_file
    with open(json_path + json_file,encoding="utf8") as file:
        json_content = json.load(file)
        for tweet in json_content:
            n_tweets += 1
            clean_tokens = stopwords_stemmer(tweet["text"])
            term_freq = Counter(clean_tokens)
            tweet_id = tweet["id"]
            norm = 0
            tweets_dict[tweet_id] = [file_id,{},norm] #file_id,tf_idf,norm
            for term in term_freq:
                freq = term_freq[term]
                
                if not (term in terms_dict):
                    terms_dict[term] = len(terms_dict)
                
                term_id = terms_dict[term]
                tweets_dict[tweet_id][1][term_id]  = 0.0

                if not (term_id in inverted_index):
                    inverted_index[term_id] = {tweet_id : freq}
                else:
                    inverted_index[term_id][tweet_id] = freq
```

Por otra parte, procedemos a llenar nuestro diccionario que almacena el ```DF``` de nuestros términos donde indexados por ```term_id``` le asignamos la longitud de la lista de los tweets donde se encuentra, a su vez asignamos el ```n_term``` encontrados igual a la longitud del diccionario de términos.



```python
for term_id in inverted_index:
    tweet_list = inverted_index[term_id]
    terms_df_dict[term_id] = len(tweet_list)

n_terms = len(terms_dict)
```

Consiguientemente, procedemos a asignar los campos de TF_IDF del diccionario de tweets y la norma de la siguiente forma:
```python3
def setTF_IDF():
    for term_id in inverted_index:
        tweet_list = inverted_index[term_id]
        for tweet_id in tweet_list:
            tweets_dict[tweet_id][1][term_id] = getTF_IDF(tweet_list, tweet_id)

def setNorm():
    for tweet_id in tweets_dict:
        tweet_list = tweets_dict[tweet_id][1]
        tweets_dict[tweet_id][2] = getNorm(tweet_list)
```

En consecuencia y cómo último paso, serializaremos y almacenaremos en archivos binarios ```.DAT``` todos los diccionarios y variables usadas de la siguiente forma, con esto podremos acceder a todos los diccionarios generados a través de la memoria secundaria y podrán ser cargados a memoria principal sin la necesidad de volver a realizar todo este proceso.
```python
#Files
data = [inverted_index,terms_dict,files_dict,tweets_dict,terms_df_dict,n_tweets,n_terms]
filenames = ['inverted_index', 'terms_dict', 'files_dict','tweets_dict','terms_df_dict','n_tweets','n_terms']
i = 0

# Data Serialization
for d in data:
    file = open (bin_path + filenames[i] + '.dat','wb+')
    pickle.dump(d,file)
    file.close()
    i += 1
```