# Playground Catalog Touchpoints - Guide

##### En esta guia vas a encontrar los pasos para ejecutar el Playground del catalogo de las secciones que se encuentran disponibles en la Home de  Delivery.

---

1. Desde algun MDS invocar la pantalla de DevMode. 
Para instrucciones detalladas sobre como hacer esto ver [documentacion](https://sites.google.com/mercadolibre.com/mobile/arquitectura/developer-mode).

![RPReplay_Final1667215036](https://user-images.githubusercontent.com/97110592/199000843-730216cf-374f-4e2e-be25-afe20e89104e.gif)


2. En la pantalla de DevMode ir a la seccion Proxy

![proxyCaptura](https://user-images.githubusercontent.com/97110592/199000900-2792929c-caf1-4c46-a5c8-a601c20a405b.png)

3. Desde la pantalla de Proxy, tocar boton **Importar**

![Simulator Screen Shot - iPhone 13 - 2022-10-31 at 09 01 40](https://user-images.githubusercontent.com/97110592/199003475-bb8ee6dc-3513-4668-937d-c44e3dd30026.png)

4. Copiar y pegar el JSON con las rules. 

```
[
   {
      "actions":[
         {
            "caseKey":0,
            "value":{
               "matchValue":"\\/mpmobile\\/(beta|proxy|iota|omega|delta|gamma|sigma|zeta|alpha)?\\/?(.*)",
               "replaceValue":"/sections",
               "actionType":0,
               "uniqueId":""
            }
         },
         {
            "caseKey":1,
            "value":{
               "matchValue":"(api|mobile).mercadopago.com",
               "replaceValue":"https://private-455d39-touchpointsectionsv0.apiary-mock.com",
               "actionType":0,
               "uniqueId":""
            }
         }
      ],
      "condition":{
         "host":"(api|mobile).mercadopago.com",
         "path":"\\/mpmobile\\/(beta|proxy|iota|omega|delta|gamma|sigma|zeta|alpha)?\\/?(.*)",
         "query":""
      },
      "isEnabled":true,
      "name":"Touchpoint-sections"
   }
]
```

5. Una vez pegado el JSON, tocar el boton **Importar Texto**.

![RPReplay_Final1667215843](https://user-images.githubusercontent.com/97110592/199001532-88f2016f-1285-476c-8315-5181111d1865.gif)

6. En la pantalla de Proxy verificar que el item **Proximity home-sections** este activado.

![IMG_1171E0E9327E-1](https://user-images.githubusercontent.com/97110592/199003060-8895ae35-bfe2-441b-ad30-06c46095c1cf.jpeg)


7. En la pantalla de DevMode tenemos que asegurarnos que el switch de DeveloperMode y Proxy esten activados.

![switchescaptura](https://user-images.githubusercontent.com/97110592/199001575-7067a47e-fb2e-4ad9-ba7b-5b980ed6dbcd.PNG)


8. **Listo!** Ahora desde la Home de Delivery vas a poder ver las secciones disponibles en nuestro catalogo.

![Simulator Screen Recording - iPhone 13 - 2022-10-31 at 08 39 02](https://user-images.githubusercontent.com/97110592/199001639-0ab5fa95-df2f-468d-8e9a-1245f8005ede.gif)

