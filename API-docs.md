## cómo cargar sucursales nuevas

```python
In [1]: requests.post('http://localhost:8000/api/v1/sucursales/', 
          {'ciudad': "5551", 
           'direccion': 'alzamendi 134',  
            'nombre': 'jardin espinoza', 
            'cadena':"15"})
Out[2]: <Response [201]>
```

si se tiene el dato de ubicacion, basta enviarlo como un string con cualquier estructura con dos numeros reales que son lon y lat (en ese orden)

```python
In [2]: requests.post('http://localhost:8000/api/v1/sucursales/', 
          {'ciudad': "5551", 
           'direccion': 'alzamendi 134',  
           'ubicacion' : 'POINT (-54.3454545, -45.23)', 
            'nombre': 'jardin espinoza', 
            'cadena':"15"})
Out[2]: <Response [201]>
```

tambien es válido ` 'ubicacion' : '-54.3454545  -45.23', `   o cualquiera que respete el orden de los numeros 

