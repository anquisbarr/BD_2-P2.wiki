Para el preprocesamiento de todos el texto de los tweets recuperados se utiliza la libreria ```nltk``` en conjunto de su set de ```stopwords```. Con ello, se desarrollo la siguiente función que se encarga de ```tokenizar``` todas las palabras encontradas en el idioma español y son almacenadas en un arreglo trás la filtración de los tokens a través del ```stoplist``` y términos encontrados en los tweets que deben de ser filtrados. Vease a continuación:
```python
def stopwords_stemmer(tweet_text):
    tokens = nltk.word_tokenize(tweet_text)
    stoplist = stopwords.words("spanish")
    stoplist += ['/…','--','RT','`','@','|','¿','?', '¡', '!', '.', ',',
                 ';', '«', '»', ':', '(', ')', '"','#', '$', '^', '&',
                '*', '%','IndianArmyPeoplesArmy']
    tokens_clean = tokens.copy()

    for token in tokens:
        if token in stoplist:
            tokens_clean.remove(token)
```
Luego una vez realizado este primer filtrado, se utiliza la misma libreria y su componente ```SnowballStemmer``` para la reduccion de palabras a su ```root``` y por ultimo se reemplaza en el mismo arreglo para ser retornado.
```python3
stemmer = SnowballStemmer("spanish")
    for i in range(len(tokens_clean)):
        tokens_clean[i] = stemmer.stem(tokens_clean[i])
        
    return tokens_clean
```