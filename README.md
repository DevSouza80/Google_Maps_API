# 📍 Projeto Google Maps com JavaScript

## 📌 Descrição
Este projeto demonstra a integração da API do Google Maps em uma página web, exibindo um mapa com um marcador e uma janela de informação (InfoWindow).

O mapa é inicializado com coordenadas específicas e permite interação ao clicar no marcador, exibindo um conteúdo personalizado.

---

## 🚀 Tecnologias utilizadas
- HTML5  
- CSS3  
- JavaScript (Vanilla JS)  
- Google Maps API  

---

## 🗺️ Funcionalidades
- Exibir mapa interativo
- Definir localização inicial (latitude e longitude)
- Adicionar marcador no mapa
- Exibir informações ao clicar no marcador
- Personalizar zoom e tipo de mapa

---

## 📂 Estrutura do projeto
/projeto
├── index.html
├── js/
│ └── functions.js
└── css/ (opcional)

---

## ⚙️ Funcionamento do código

### 🔹 Inicialização do mapa

```javascript
function initialize(){
    var mapProp = {
        center: new google.maps.LatLng(-27.648598, -48.577423),
        scrollWheel: false,
        zoom: 12,
        mapTypeId: google.maps.MapTypeId.ROADMAP
    }

    map = new google.maps.Map(document.getElementById("mapa"), mapProp);
}
🔹 Adicionando marcador
function addMarker(lat, long, icon, content){
    var latLng = {'lat': lat, 'lng': long};

    var marker = new google.maps.Marker({
        position: latLng,
        map: map,
        icon: icon
    });
}
🔹 InfoWindow
var infoWindow = new google.maps.InfoWindow({
    content: content,
    maxWidth: 200,
    pixelOffset: new google.maps.Size(0,20)
});

🔹 Evento de clique
google.maps.event.addListener(marker, 'click', function(){
    infoWindow.open(map, marker);
});

🔹 Exemplo de uso
var conteudo = '<p style="color:black;font-size:13px;padding:10px 0;">Meu endereço</p>';

addMarker(-27.616637, -48.5923228, '', conteudo);

🌐 HTML do mapa

<div class="map-wrapper">
    <h2>Faça uma visita</h2>
    <div class="map" id="mapa"></div>
</div>
🔑 Integração com Google Maps

<script src="https://maps.googleapis.com/maps/api/js?key=SUA_API_KEY&callback=initMap"></script>

▶️ Como executar
Baixe o projeto
Abra o arquivo index.html no navegador
Certifique-se de ter internet ativa
Insira uma API Key válida

🧠 Conceitos importantes
google.maps.Map → cria o mapa
google.maps.Marker → cria marcadores
google.maps.InfoWindow → cria popups
LatLng → define coordenadas
Eventos (addListener) → interações

💡 Melhorias futuras
Adicionar múltiplos marcadores
Usar ícones personalizados
Integrar com banco de dados (MySQL)
Implementar geolocalização do usuário
Tornar o mapa responsivo

👨‍💻 Autor

Projeto desenvolvido para fins de estudo da API do Google Maps.****
