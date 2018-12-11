### Resumen de la entrega
Se trabajo sobre la funcionalidad de agregar campos personalizados por parte de un usuario de SPOR a una nueva aplicación creada. Ademas se le dio la posiblidad de crear roles, gracias a esto cambio la manera de realizar calificaciones entre usuarios, ahora es mas versatil y se pueden calificar hasta 5 interacciones diferentes por aplicación.
Se trabajo tambien en los metodos de la api para permitir a las aplicaciones obtener los distintos roles, tipos de valores de calificación, campos personalizados y calificaciones para los usuarios.
Además se encontraron algunos problemas con la tecnología, para realizar los test. El ORM se comporta distinto para la base de datos de test, que usa un motor en memoria y la base de datos aplicativa, que usa POSTGRES.

### Casos de uso

![casos uso entrega 3](http://www.plantuml.com/plantuml/img/XPB1JiCm38RlUGeVuS0he4qLN3V1u6uITukKnfMJLDgU7cVLe2sekyNA__d_utYJCaekNJ21sWoPGVpnbC5v8PizHsFCUy_oaKZWwHaU6Y4K650y9ZYSlEoLFs_x_d6ksvPCCNkBacXnjVlAdY91YGZULLMhEgjcqACWM7IurlgJ87ZDxHWShGbVWZyIlB9qcA_Q1iF2QuMkBmNXGEaMQuHbB6lwUtI3NSy9zYI9e-8NpPng4FidoDtknaphNuyI8HOQ6Ahrhhrg_rVEJ7NiGb3Zh76thvhCkwIYdy-f9lf1HnEER1Tlgq2SMioHDqg5mZ3kmdme59rQPrsUZHvrGxy1)

Casos de uso (Nuevos)

ThirdPartyApp: 
* Obtiene listado de usuarios: Una aplicación integrada tiene que poder pedir el listado de los usuarios que tiene creados.

SporUser:
* Crear campos personalizados para calificar una ThirdPartyApp: al momento de configurar la aplicación el usuario de Spor tiene que poder agregar campos de calificación personalizados además de la puntuación principal de una calificación. Estos campos tienen que poder ser de tipo numerico o de tipo texto.
* Crear roles para calificar una ThirdPartyApp: se tiene que poder configurar en una ThirdPartyApp los roles que van a ser calificados por los usuarios.

### Diagrama de Clases

![Diagrama de Clases](http://www.plantuml.com/plantuml/img/bLPDJnin4Btlhx1o2cb0uXgf5RHgAmwbA85U4BBCxYHOx9TiRr0KyTyx_jfTEqu4jutzPZpptfk1AwcOK5rLPdd9f2Htebdp4bOWjZm7ii--a3r25C_VIIw0APWMF5UajJXQCCNE5ZviZExQGgDvhM03eW_WnPnyCCC6r5GgmUiDWOhnSeHwpxAeKd9nyQs_pbmt3nB4t_LrspfKgXtt0cjRobfENs4t9-wiXZVQOGhgd-_pHMKQb4oamfZx5owAEoHvTooEjcm3qm17bFw5MTevwHb45AsxwXb4Nw40sNGY1qqDs_2QgKQatrWtWkekOaRxbXwVne45bA30nFOIye867A08CS5MXW6IlWyfSLejKOoFo1HAPDgWULFBhXhnOe_HObjUWC2gTVROMxulWNVeomHAqrjk8KOEccnPsS6Sb5mgikPG5ZBz5jMHLWJKjC-ddM8U3XX19P3Q4H-MDPFsu3JYqf4Pd9uQPZSnVXhTREgwMYPO9LrlUITLKr7J8jKdfumTJJxQngMr357LK0ivbSGQCFBUgLdw19Ik1JRZh1GvwrGeAmewPiA73Xq6F5a6CU4FS_eFlO9vclgNlasEMv0yDCcd7z0UIjeWs9J74I4Bnt79jpF0HKN2m_jTYvEzkb_UtFucNyd4aZV9RX_-VF-vr2TskKrqvGaRet-pyNXdeN3-PyqgyDy5o5pmLfVWZpZkYYmjoCApAvkriXJBRBGV5yHSc7sQPUTkXAW4_536IZCcDZWoizdh6nFo336u8BYsEXLDEKMbCD6oAK6EhtH9-ivMc0tjzmLgwh3zrQZ3rM67VPmVwhrlMfSyvkMPD_wpHLTr0bBioSu6eL5DusX4gUjy36HvCWMFjxXbrv0wb60o7HfYOLSeLVXzN3M7CWz5Vza7Mgmf1XPI8k_xXAQUzt7PQA-RyLh7llt-3ywHWMt32xnbySYE19gJP93Vx6HIiNet8RFpSpAvd4HEN-YXbqdWqFZ2o4fbtWWeFePLBqpP08U_T60R5ukt2DQDZFO9QJ0ojAZLoVosYgOqwCixT0C9x12-5jMQpDmNF9JXI_Sp4QL9ydu5TO7_4ly7)