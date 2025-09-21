# Nodos de la red

Los elementos implementados en Cisco Packet Tracer para esta simulación son:

- WLAN Alcaldía  
  - IoT Board #1 (SBC con sensores y actuadores)  
  - IoT Board #2 (SBC con sensores y actuadores)  
  - IoT Board #3 (SBC con servicio MQTT Broker)  
  - Access Point inalámbrico  
  - Router de la Alcaldía  
  - Laptop conectada por Wi-Fi  
  - Smartphone conectado por Wi-Fi  

- Internet  
  - Cloud (proveedor de servicios de Internet)  

- Oficina Remota (Gobernación)  
  - Router remoto  
  - Access Point inalámbrico  
  - PC administrativo conectado por Ethernet  
  - Laptop conectada por Wi-Fi  
  - Smartphone conectado por Wi-Fi  

# Medios de comunicación

- Conexiones cableadas (Ethernet)   
  - Access Point Alcaldía ↔ Router Alcaldía ↔ Cloud
  - Cloud ↔ Modem ↔ Router Oficina Remota
  - Router Oficina Remota ↔ Access Point Oficina Remota ↔ PC Administrativo

- Conexiones inalámbricas (Wi-Fi)  
  - IoT Boards ↔ Access Point Alcaldía  
  - Laptop Alcaldía ↔ Access Point Alcaldía  
  - Smartphone Alcaldía ↔ Access Point Alcaldía  
  - Laptop Oficina Remota ↔ Access Point Oficina Remota  
  - Smartphone Oficina Remota ↔ Access Point Oficina Remota  

# Programación de los elementos

A continuación se presentan las configuraciónes, modificación y código necesario para construir la red completa.

## WLAN Alcaldía

### SBC Dispositivos IoT

Para programar los ESP32 bastan con instalar la aplicación MQTT Client y en la pestaña de programación reemplazar el archivo `main.py` con el siguiente código. Al ejecutar el programa nuevamente se unirá automáticamente al broker con las credenciales por defecto y empezará a publicar los datos que lee cada segundo.

```c
# ===== Importaciones necesarias =====
from cli import *                  # Interfaz de linea de comando
from gui import *                  # Interfaz grafica
import json                        # Para codificar/decodificar JSON
import mqttclient                  # Cliente MQTT para comunicacion
from time import *                 # Para usar delay()
from gpio import *                 # Para manejar pines digitales
from environment import Environment # Para leer variables de entorno (rain, water level)
import random                      # Para simular tilt y vibracion

# ===== Pines digitales para actuadores =====
LED_PIN = 2       # Pin digital para LED
BUZZER_PIN = 1    # Pin digital para buzzer

# ===== Umbrales de sensores =====
RAIN_THRESHOLD = 90.0
WATER_HIGH_THRESHOLD = 15.0
VIB_THRESHOLD = 1.5
TILT_DELTA_THRESHOLD = 1.5
TILT_ABS_THRESHOLD = 4.0

# ===== Temporizacion y MQTT =====
LOOP_MS = 1000                     # Tiempo entre publicaciones en milisegundos
TOPIC = "Data"                     # Topic del broker MQTT
DEFAULT_BROKER = "192.168.25.2"    # Broker por defecto
DEFAULT_USER = "IOT_MARTIN_NICOLAS"  # Usuario por defecto
DEFAULT_PASS = "IOT123"              # Contrasena por defecto

# ===== Variables internas =====
prev_tilt = 0.0
first_loop = True
blink_state = False                # Estado para parpadeo LED
beep_toggle = False                # Estado para beep intermitente

# ===== Variables para simular tilt y vibracion =====
TILT_MIN = 0.0
TILT_MAX = 5.0
TILT_VARIATION = 0.01
tilt_value = round(random.uniform(TILT_MIN, TILT_MAX), 2)

VIB_BASE = 1.0
VIB_VARIATION = 0.01
VIB_SPIKE_PROB = 0.05
VIB_SPIKE_MAX = 1.0
vib_value = round(VIB_BASE, 2)

# ===== Funciones GUI/MQTT =====
def guiEvent(type, args):
    """
    Maneja los eventos de la GUI (conectar, desconectar, publicar, etc.)
    """
    data = json.loads(args)
    mqttclient.init()

    if type == "connect":
        broker = data.get("broker_address") or DEFAULT_BROKER
        user = data.get("username") or DEFAULT_USER
        pwd = data.get("password") or DEFAULT_PASS
        mqttclient.connect(broker, user, pwd)

    elif type == "disconnect":
        mqttclient.disconnect()

    elif type == "subscribe":
        mqttclient.subscribe(data["topic"])

    elif type == "unsubscribe":
        mqttclient.unsubscribe(data["topic"])

    elif type == "publish":
        mqttclient.publish(data["topic"], data["payload"], data["qos"])

    elif type == "state":
        GUI.update("state", json.dumps(mqttclient.state()))

def on_gui_update(msg, data):
    """
    Actualiza la GUI con los datos recibidos desde el broker.
    """
    GUI.update(msg, json.dumps(data))

# ===== Leer sensores =====
def read_sensors():
    """
    Simula la lectura de sensores: lluvia, nivel de agua, tilt, vibracion.
    """
    global tilt_value, vib_value

    # Lluvia y nivel de agua desde Environment
    lluvia_pct = round(Environment.get("Rain"), 2)
    water = round(Environment.get("Water Level"), 2)

    # Simular tilt
    tilt_change = random.uniform(-TILT_VARIATION, TILT_VARIATION)
    tilt_value += tilt_change
    tilt_value = max(min(tilt_value, TILT_MAX), TILT_MIN)
    tilt_value = round(tilt_value, 2)

    # Simular vibracion
    vib_value = VIB_BASE + random.uniform(-VIB_VARIATION, VIB_VARIATION)
    if random.random() < VIB_SPIKE_PROB:
        vib_value += random.uniform(0.5, VIB_SPIKE_MAX)
    vib_value = max(vib_value, 0)
    vib_value = round(vib_value, 2)

    return lluvia_pct, tilt_value, vib_value, water

# ===== Logica de riesgos y actuadores =====
def process_logic():
    """
    Aplica la logica de decision: combina senales para activar alarmas,
    controla LED y buzzer con HIGH/LOW y prepara mensajes LCD/MQTT.
    """
    global prev_tilt, first_loop, blink_state, beep_toggle

    # Leer sensores
    lluvia, tilt, vibration, water = read_sensors()

    # Calcular delta de tilt
    tilt_delta = 0.0
    if not first_loop:
        tilt_delta = abs(tilt - prev_tilt)
    else:
        first_loop = False

        # Evaluar condiciones de riesgo
    isRaining = lluvia >= RAIN_THRESHOLD
    isWaterHigh = water >= WATER_HIGH_THRESHOLD
    isVibrating = vibration >= VIB_THRESHOLD
    isTiltChanging = tilt_delta >= TILT_DELTA_THRESHOLD or tilt >= TILT_ABS_THRESHOLD

    # Contar cuantas condiciones estan activas
    risk_count = sum([isRaining, isWaterHigh, isVibrating, isTiltChanging])

    # Determinar nivel de riesgo
    riesgoMaximo = (risk_count == 4)   # todas las condiciones
    riesgoSecundario = (risk_count >= 2 and not riesgoMaximo)  # al menos dos condiciones


    # ===== Control de actuadores =====
    if riesgoMaximo:
        # LED parpadea, buzzer encendido continuo
        blink_state = not blink_state
        digitalWrite(LED_PIN, HIGH if blink_state else LOW)
        digitalWrite(BUZZER_PIN, HIGH)

    elif riesgoSecundario:
        # LED fijo encendido, buzzer alterna
        digitalWrite(LED_PIN, HIGH)
        beep_toggle = not beep_toggle
        digitalWrite(BUZZER_PIN, HIGH if beep_toggle else LOW)

    else:
        # Todo apagado
        digitalWrite(LED_PIN, LOW)
        digitalWrite(BUZZER_PIN, LOW)

    # Guardar tilt para siguiente ciclo
    prev_tilt = tilt

    # ===== Preparar mensaje LCD =====
    lluvia_str = "%.1f" % lluvia
    tilt_str = "%.1f" % tilt
    vib_str = "%.1f" % vibration
    water_str = "%.1f" % water

    line1 = "L:" + lluvia_str + " T:" + tilt_str
    line2 = "V:" + vib_str + " W:" + water_str
    lcd_string = line1 + "\n" + line2

    if riesgoMaximo:
        lcd_string = "PELIGRO MAXIMO\nEVACUE ZONA"
    elif riesgoSecundario:
        lcd_string = "ALERTA RIESGO\nREVISAR ZONA"

    customWrite(0, lcd_string)

    # ===== Debug en consola =====
    print("LED:", digitalRead(LED_PIN), "Buzzer:", digitalRead(BUZZER_PIN))
    print("LCD:", lcd_string)
    print("Rain:", lluvia, "Water:", water, "Tilt:", tilt, "Vibration:", vibration)
    print("Riesgo:", "maximo" if riesgoMaximo else ("secundario" if riesgoSecundario else "normal"))

    # ===== Payload MQTT =====
    payload = {
        "lluvia": lluvia,
        "tilt": tilt,
        "vibration": vibration,
        "water": water,
        "riesgo": "maximo" if riesgoMaximo else ("secundario" if riesgoSecundario else "normal")
    }
    return payload

# ===== Main =====
def main():
    """
    Inicializa el sistema y ejecuta el ciclo principal:
    - Lee sensores
    - Procesa logica de riesgos
    - Publica en MQTT
    - Actualiza GUI y LCD
    """
    GUI.setup()
    CLI.setup()
    mqttclient.init()
    mqttclient.onGUIUpdate(on_gui_update)
    mqttclient.connect(DEFAULT_BROKER, DEFAULT_USER, DEFAULT_PASS)

    while True:
        payload = process_logic()  # Ejecutar logica
        mqttclient.publish(TOPIC, json.dumps(payload), qos=0)
        delay(LOOP_MS)            # Esperar entre iteraciones

# ===== Ejecutar main =====
if __name__ == "__main__":
    main()
```


### SBC MQTT Broker

Para programar el broker tambien solo es necesario instalar la aplicación MQTT Broker desde el desktop y reemplazar el archivo `main.py` con este código, esto lo que garantiza es que se creen automáticamente las credenciales para el acceso al broker.

```c
from cli import *
from gui import *
import json
import mqttbroker
from time import *

def guiEvent(type, args):
	data = json.loads(args)
	
	if type == "state":
		GUI.update("state", json.dumps(mqttbroker.state()))
		mqttbroker.update_authorized_users_table()
		mqttbroker.update_clients_table()
		mqttbroker.update_subscriptions_table()
	elif type == "enable_service":
		mqttbroker.enable_service()
	elif type == "disable_service":
		mqttbroker.disable_service()
	elif type == "add_user":
		if mqttbroker.add_user(data["username"], data["password"]):
			GUI.update("add_user_success", json.dumps({"username": data["username"], "password": data["password"]}))
		else:
			GUI.update("add_user_fail", json.dumps({"username": data["username"], "password": data["password"]}))
		mqttbroker.update_authorized_users_table()
	elif type == "remove_user":
		if mqttbroker.remove_user(data["username"]):
			GUI.update("remove_user_success", json.dumps({"username": data["username"]}))
		else:
			GUI.update("remove_user_fail", json.dumps({"username": data["username"]}))
		mqttbroker.update_authorized_users_table()

def cliEvent(type, args):
	if type == "invoked" and args[0] == "mqttbroker":
		if len(args) == 1 or len(args) == 2 and args[1] == "-?" or args[1] == "/?":
			print_cli_usage()
			CLI.exit()
		elif len(args) > 1 and args[1] != "-?" and args[1] != "/?":
			if len(args) == 2 and args[1] == "enable-service":
				mqttbroker.enable_service()
				print "Success: MQTT broker service enabled."
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "disable-service":
				mqttbroker.disable_service()
				print "Success: MQTT broker service disabled."
				print ""
				CLI.exit()
			elif len(args) > 2 and len(args) < 5 and args[1] == "add-user":
				password = ""
				
				if len(args) == 4:
					password = args[3]
				
				if mqttbroker.add_user(args[2], password):
					GUI.update("add_user_success", json.dumps({"username": args[2], "password": password}))
					print "Success: added new user " + args[2] + "."
				else:
					GUI.update("add_user_fail", json.dumps({"username": args[2], "password": password}))
					print "Error: could not add new user " + args[2] + "."
				
				print ""
				CLI.exit()
			elif len(args) == 3 and args[1] == "remove-user":
				if mqttbroker.remove_user(args[2]):
					GUI.update("remove_user_success", json.dumps({"username": args[2]}))
					print "Success: removed user " + args[2] + "."
				else:
					GUI.update("remove_user_fail", json.dumps({"username": args[2]}))
					print "Error: could not remove user " + args[2] + "."
				
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "display-last-event":
				events = mqttbroker.state()["events"]
				
				if len(events) > 0:
					print events[-1]
				
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "display-all-events":
				events = mqttbroker.state()["events"]
				
				for event in events:
					print event
				
				print ""
				CLI.exit()
			else:
				print_cli_usage()
				CLI.exit()
	elif type == "interrupted":
		CLI.exit()

def print_cli_usage():
	print "MQTT Broker"
	print ""
	print "Usage:"
	print "mqttbroker enable-service"
	print "mqttbroker disable-service"
	print "mqttbroker add-user <username> [password]"
	print "mqttbroker remove-user <username>"
	print "mqttbroker display-last-event"
	print "mqttbroker display-all-events"
	print ""

def on_gui_update(msg, data):
	GUI.update(msg, data)

def main():
	GUI.setup()
	CLI.setup()
	mqttbroker.init()
	mqttbroker.onGUIUpdate(on_gui_update)
	mqttbroker.add_user("IOT_MARTIN_NICOLAS", "IOT123")
	
	while True:
		delay(60000)

if __name__ == "__main__":
	main()
```

### Smarthphone y Laptop

Para configurar todos los dispositivos que se conecten al Broker, solo es necesario instalar MQTT Client y reemplazar el código en el archivo `[gui]script.js`. Esto se hace con la finalidad de generar un dahsboard en tiempo real que permita ver los datos que se están publicando actualmente.

```c
// mantener la llamada original para pedir el estado al SBC
guiEvent("state", JSON.stringify({}));

// --- Variables globales para dashboard ---
var chartsCreated = false;                     // indica si ya se creó el dashboard en DOM
var historyData = {                            // historiales por variable
    lluvia: [],
    water: [],
    tilt: [],
    vibration: []
};
var MAX_POINTS = 20;                           // cuantos puntos conservar por gráfico

// --- Document ready: manejadores originales (connect/subscribe/publish) ---
$(document).ready(function() {
    // Boton Connect
    $("#btnConnect").on("click", function() {
        if ($("#btnConnect").text() == "Connect") {
            var broker_address = $("#inputBrokerAddress").val();
            var username = $("#inputUsername").val();
            var password = $("#inputPassword").val();
            
            if (!is_valid_address(broker_address)) {
                $("#msgConnection").removeClass("text-success").addClass("text-warning");
                $("#msgConnection").text("Error: invalid broker address.");
            } else if (!username && password) {
                $("#msgConnection").removeClass("text-success").addClass("text-warning");
                $("#msgConnection").text("Error: username cannot be empty while password is non-empty.");
            } else {
                guiEvent("connect", JSON.stringify({"broker_address": broker_address, "username": username, "password": password}));
            }
        } else {
            guiEvent("disconnect", JSON.stringify({}));
        }
    });
    
    // Boton Subscribe
    $("#btnSubscribe").on("click", function() {
        var topic = $("#inputSubscribeTopic").val();
        
        if (!topic) {
            $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgSubscribeTopic").text("Error: topic cannot be empty.");
        } else if (topic.indexOf("$") === 0) {
            $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgSubscribeTopic").text("Error: topic cannot start with $.");
        } else if ((topic.indexOf("#") > -1) && (topic.slice(-2) !== "/#")) {
            $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgSubscribeTopic").text("Error: multi-level wildcard must be at the end of the topic.");
        } else {
            guiEvent("subscribe", JSON.stringify({"topic": $("#inputSubscribeTopic").val()}));
        }
    });
    
    // Boton Unsubscribe
    $("#btnUnsubscribe").on("click", function() {
        var topic = $("#selectUnsubscribeTopic").val();
        
        if (!topic) {
            $("#msgUnsubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgUnsubscribeTopic").text("Error: no topic selected.");
        } else {
            guiEvent("unsubscribe", JSON.stringify({"topic": $("#selectUnsubscribeTopic").val()}));
        }
    });
    
    // Control QoS (original)
    $("#inputQoS").keydown(function(e) {
        var input = $("#inputQoS")[0];
        var val = $("#inputQoS").val();
        
        if (!val && e.which !== 48 && e.which !== 49 && e.which !== 50) {
            e.preventDefault();
        } else if (val && !is_text_selected(input) && e.which !== 8) {
            e.preventDefault();
        } else if (val && is_text_selected(input) && e.which !== 8 && e.which !== 48 && e.which !== 49 && e.which !== 50) {
            e.preventDefault();
        }
    });

    // Publish original
    $("#btnPublish").on("click", function() {
        var topic = $("#inputPublishTopic").val();
        var qos = $("#inputQoS").val();
        
        if (!qos) {
            qos = "0";
        }
        
        if (topic && (topic.indexOf("#") === -1) && (topic.indexOf("+") === -1)) {
            guiEvent("publish", JSON.stringify({"topic": topic, "payload": $("#inputPublishPayload").val(), "qos": qos}));
        } else if (topic === "") {
            $("#msgPublish").removeClass("text-success").addClass("text-warning");
            $("#msgPublish").text("Error: topic cannot be empty.");
        } else if ((topic.indexOf("#") !== -1) || (topic.indexOf("+") !== -1)) {
            $("#msgPublish").removeClass("text-success").addClass("text-warning");
            $("#msgPublish").text("Error: topic cannot contain wildcard characters.");
        }
    });
});

// --- Funciones auxiliares originales (is_valid_address/is_text_selected) ---
function is_valid_address(addr) {
    return /^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$|^\s*((([0-9A-Fa-f]{1,4}:){7}([0-9A-Fa-f]{1,4}|:))|(([0-9A-Fa-f]{1,4}:){6}(:[0-9A-Fa-f]{1,4}|((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3})|:))|(([0-9A-Fa-f]{1,4}:){5}(((:[0-9A-Fa-f]{1,4}){1,2})|:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3})|:))|(([0-9A-Fa-f]{1,4}:){4}(((:[0-9A-Fa-f]{1,4}){1,3})|((:[0-9A-Fa-f]{1,4})?:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){3}(((:[0-9A-Fa-f]{1,4}){1,4})|((:[0-9A-Fa-f]{1,4}){0,2}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){2}(((:[0-9A-Fa-f]{1,4}){1,5})|((:[0-9A-Fa-f]{1,4}){0,3}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){1}(((:[0-9A-Fa-f]{1,4}){1,6})|((:[0-9A-Fa-f]{1,4}){0,4}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(:(((:[0-9A-Fa-f]{1,4}){1,7})|((:[0-9A-Fa-f]{1,4}){0,5}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:)))(%.+)?\s*$/.test(addr);
}

function is_text_selected(input) {
    if (typeof input.selectionStart === "number") {
        return input.selectionStart === 0 && input.selectionEnd === input.value.length;
    } else if (typeof document.selection !== "undefined") {
        input.focus();
        return document.selection.createRange().text === input.value;
    }
}

// --- funciones de UI (estado conectado/desconectado etc) se mantienen exactamente como estaban ---
function state(bConnected, broker_address, username, password, subscriptions, messages, events) {
    if (bConnected) {
        connected(broker_address, username, password, subscriptions, messages);
    }
    
    $.each(events, function(key, value) {
        $("#eventLogPanelBody").append("<samp class=\"event\"></samp><br>");
        $(".event").last().text(JSON.stringify(value));
    });
}

function connected(broker_address, username, password, subscriptions, messages) {
    $("#inputBrokerAddress").prop("readonly", true).val(broker_address);
    $("#inputUsername").prop("readonly", true).val(username);
    $("#inputPassword").prop("readonly", true).val(password);
    $("#btnConnect").removeClass("btn-success").addClass("btn-danger").text("Disconnect");
    $("#msgConnection").text("");
    $("#subscriptionsPanel").removeClass("collapse");
    
    $.each(subscriptions, function(key, value) {
        $("#selectUnsubscribeTopic").append($("<option></option>").attr("value", value).text(value));
    });
    
    $("#publishPanel").removeClass("collapse");
    $("#messagesPanel").removeClass("collapse");

    $.each(messages, function(key, value) {
        $("#messagesPanelBody").append("<samp class=\"message\"></samp><br>");
        $(".message").last().text(JSON.stringify(value));
    });
}

function server_unavailable() {
    $("#msgConnection").removeClass("text-success").addClass("text-warning");
    $("#msgConnection").text("Error: connection refused, server unavailable.");
}

function unauthorized() {
    $("#msgConnection").removeClass("text-success").addClass("text-warning");
    $("#msgConnection").text("Error: connection refused, not authorized.");
}

function disconnected() {
    $("#inputBrokerAddress").prop("readonly", false);
    $("#inputUsername").prop("readonly", false);
    $("#inputPassword").prop("readonly", false);
    $("#btnConnect").removeClass("btn-danger").addClass("btn-success").text("Connect");
    $("#msgConnection").text("");
    $("#subscriptionsPanel").addClass("collapse");
    $("#inputSubscribeTopic").val("");
    $("#msgSubscribeTopic").text("");
    $("#selectUnsubscribeTopic").empty();
    $("#msgUnsubscribeTopic").text("");
    $("#publishPanel").addClass("collapse");
    $("#inputPublishTopic").val("");
    $("#inputPublishPayload").val("");
    $("#msgPublish").text("");
    $("#messagesPanel").addClass("collapse");
    $("#messagesPanelBody").html("");
}

function subscribe_success(topic) {
    $("#selectUnsubscribeTopic").append($("<option></option>").attr("value", topic).text(topic));
    $("#msgSubscribeTopic").removeClass("text-warning").addClass("text-success");
    $("#msgSubscribeTopic").text("Success: subscribed to " + topic + ".");
}

function subscribe_fail(topic) {
    $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
    $("#msgSubscribeTopic").text("Error: already subscribed to " + topic + ".");
}

function unsubscribe_success(topic) {
    $("#selectUnsubscribeTopic option[value='" + topic + "']").remove();
    $("#msgUnsubscribeTopic").removeClass("text-warning").addClass("text-success");
    $("#msgUnsubscribeTopic").text("Success: unsubscribed from " + topic + ".");
}

function unsubscribe_fail(topic) {
    $("#msgUnsubscribeTopic").removeClass("text-success").addClass("text-warning");
    $("#msgUnsubscribeTopic").text("Error: already unsubscribed from " + topic + ".");
}

function publish_success(topic, payload, qos) {
    $("#msgPublish").removeClass("text-warning").addClass("text-success");
    $("#msgPublish").text("Success: published " + payload + " to " + topic + " with QoS " + qos + ".");
}

function publish_fail(topic, payload, qos) {
    $("#msgPublish").removeClass("text-success").addClass("text-warning");
    $("#msgPublish").text("Error: could not publish " + payload + " to " + topic + " with QoS " + qos + ".");
}

// --- NUEVAS funciones: crear dashboard dinamicamente y actualizarlo ---

// --- Funciones para dashboard ---

// Crear DOM para el dashboard (tiles, progressbars y canvas)
function createDashboardUI() {
    if (chartsCreated) return;
    chartsCreated = true;

    var card = $("<div></div>").addClass("card bg-secondary text-white mb-3").attr("id","dashboardCard");
    var header = $("<div></div>").addClass("card-header").text("Dashboard (live)");
    var body = $("<div></div>").addClass("card-body");
    
    var rowTiles = $("<div></div>").addClass("row mb-2");

    var tileL = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileL.append("<div class='card bg-dark text-white p-2'><div class='h6'>Lluvia</div><div id='val_lluvia' class='h4'>--</div><div class='progress'><div id='bar_lluvia' class='progress-bar' role='progressbar'></div></div></div>");
    rowTiles.append(tileL);

    var tileW = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileW.append("<div class='card bg-dark text-white p-2'><div class='h6'>Water</div><div id='val_water' class='h4'>--</div><div class='progress'><div id='bar_water' class='progress-bar' role='progressbar'></div></div></div>");
    rowTiles.append(tileW);

    var tileT = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileT.append("<div class='card bg-dark text-white p-2'><div class='h6'>Tilt</div><div id='val_tilt' class='h4'>--</div><canvas id='spark_tilt'></canvas></div>");
    rowTiles.append(tileT);

    var tileV = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileV.append("<div class='card bg-dark text-white p-2'><div class='h6'>Vibration</div><div id='val_vib' class='h4'>--</div><canvas id='spark_vib'></canvas></div>");
    rowTiles.append(tileV);

    var rowSparks = $("<div></div>").addClass("row");
    var sparkL = $("<div></div>").addClass("col-6 mb-2").append("<div class='card bg-dark text-white p-2'><div class='h6'>Lluvia (hist)</div><canvas id='spark_lluvia'></canvas></div>");
    var sparkW = $("<div></div>").addClass("col-6 mb-2").append("<div class='card bg-dark text-white p-2'><div class='h6'>Water (hist)</div><canvas id='spark_water'></canvas></div>");
    rowSparks.append(sparkL).append(sparkW);

    var riskDiv = $("<div></div>").addClass("mt-2 mb-3").attr("id","riskDiv").html("<span class='badge badge-warning'>Riesgo: --</span>");

    body.append(riskDiv);
    body.append(rowTiles);
    body.append(rowSparks);
    card.append(header).append(body);

    // insertar antes de los mensajes
    $("#messagesPanel").before(card);
}

// Dibujar sparkline con ejes y escala fija
function drawSparkline(canvasId, arr, color, yMin=0, yMax=100) {
    var canvas = document.getElementById(canvasId);
    if (!canvas) return;

    canvas.width = 360;
    canvas.height = 100;

    var ctx = canvas.getContext("2d");
    var w = canvas.width;
    var h = canvas.height;

    ctx.clearRect(0,0,w,h);
    ctx.fillStyle = "#1f2530";
    ctx.fillRect(0,0,w,h);

    // Ejes
    ctx.strokeStyle = "#666";
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(30, h-20);
    ctx.lineTo(w-5, h-20); // eje X
    ctx.moveTo(30, 10);
    ctx.lineTo(30, h-20);  // eje Y
    ctx.stroke();

    // Ticks Y
    ctx.fillStyle = "#aaa";
    ctx.font = "10px Arial";
    for (let i=0; i<=5; i++) {
        let yVal = yMin + (i*(yMax-yMin)/5);
        let yPix = h-20 - (i*(h-30)/5);
        ctx.fillText(yVal.toFixed(0), 2, yPix+3);
        ctx.beginPath();
        ctx.moveTo(25, yPix);
        ctx.lineTo(30, yPix);
        ctx.stroke();
    }

    if (!arr || arr.length < 2) return;

    // Escalar valores a rango fijo
    var stepX = (w-40) / (Math.max(arr.length - 1, 1));
    ctx.beginPath();
    ctx.strokeStyle = color;
    ctx.lineWidth = 2;
    ctx.lineJoin = "round";
    ctx.lineCap = "round";
    for (let i = 0; i < arr.length; i++) {
        let x = 30 + i * stepX;
        let y = h-20 - ((arr[i] - yMin) / (yMax - yMin) * (h-30));
        if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
    }
    ctx.stroke();
}



// actualiza UI del dashboard y dibuja sparklines
function updateDashboard(payload) {
    if (!payload) return;

    // crear UI si no esta
    if (!chartsCreated) createDashboardUI();

    // valores (asegurar numeros)
    var lluvia = parseFloat(payload.lluvia) || 0;
    var water = parseFloat(payload.water) || 0;
    var tilt = parseFloat(payload.tilt) || 0;
    var vibration = parseFloat(payload.vibration) || 0;
    var riesgo = payload.riesgo || "--";

    // push a historiales y recortar
    historyData.lluvia.push(lluvia);
    historyData.water.push(water);
    historyData.tilt.push(tilt);
    historyData.vibration.push(vibration);

    if (historyData.lluvia.length > MAX_POINTS) historyData.lluvia.shift();
    if (historyData.water.length > MAX_POINTS) historyData.water.shift();
    if (historyData.tilt.length > MAX_POINTS) historyData.tilt.shift();
    if (historyData.vibration.length > MAX_POINTS) historyData.vibration.shift();

    // actualizar textos
    $("#val_lluvia").text(lluvia.toFixed(2));
    $("#val_water").text(water.toFixed(2));
    $("#val_tilt").text(tilt.toFixed(2));
    $("#val_vib").text(vibration.toFixed(2));

    // progress bars: lluvia 0-100 (%), water 0-20 -> escala 0-100
    var pLluvia = Math.max(0, Math.min(100, lluvia));
    var pWater = Math.max(0, Math.min(100, (water / 20) * 100));

    $("#bar_lluvia").css("width", pLluvia + "%").text(Math.round(pLluvia) + "%");
    $("#bar_water").css("width", pWater + "%").text(Math.round(pWater) + "%");

    // riesgo badge
    var badge = $("<span></span>").addClass("badge");
    if (riesgo === "maximo") {
        badge.addClass("badge-danger").text("RIESGO MAXIMO");
    } else if (riesgo === "secundario") {
        badge.addClass("badge-warning").text("RIESGO SECUNDARIO");
    } else {
        badge.addClass("badge-success").text("NORMAL");
    }
    $("#riskDiv").empty().append(badge);

    // dibujar sparklines (colores distintos)
	drawSparkline("spark_lluvia", historyData.lluvia, "#4aa3df", 0, 100);
	drawSparkline("spark_water", historyData.water, "#00c49a", 0, 20);
	drawSparkline("spark_tilt", historyData.tilt, "#f39c12", 0, 5);
	drawSparkline("spark_vib", historyData.vibration, "#e74c3c", 0, 2);
}

// --- Reemplazo de message_received: mantiene output textual y actualiza dashboard ---
function message_received(data) {
    // seguir mostrando mensajes como antes
    $("#messagesPanelBody").append("<samp class='message'></samp><br>");
    $(".message").last().text(JSON.stringify(data));

    // parsear payload seguro (payload viene a veces como string JSON)
    var payload = null;
    try {
        if (typeof data.payload === "string") {
            payload = JSON.parse(data.payload);
        } else {
            payload = data.payload;
        }
    } catch (e) {
        // parseo doble posible (a veces viene con escapes)
        try {
            payload = JSON.parse(JSON.stringify(data.payload));
        } catch (e2) {
            console.error("No se pudo parsear payload:", e, e2, data);
            payload = null;
        }
    }

    if (payload) {
        // actualizar dashboard con los valores
        updateDashboard(payload);
    }
}

// --- el resto de funciones originales de eventos siguen iguales (print_event, update) ---
function print_event(data) {
    $("#eventLogPanelBody").append("<samp class=\"event\"></samp><br>");
    $(".event").last().text(JSON.stringify(data));
}

function update(type, args) {
    data = JSON.parse(args);
    
    if (type === "state") {
        state(data.connected, data.broker_address, data.username, data.password, data.subscriptions, data.messages, data.events);
    } else if (type === "connected") {
        connected(data.broker_address, data.username, data.password, data.subscriptions);
    } else if (type === "server_unavailable") {
        server_unavailable();
    } else if (type === "unauthorized") {
        unauthorized();
    } else if (type === "disconnected") {
        disconnected();
    } else if (type === "subscribe_success") {
        subscribe_success(data.topic);
    } else if (type === "subscribe_fail") {
        subscribe_fail(data.topic);
    } else if (type === "unsubscribe_success") {
        unsubscribe_success(data.topic);
    } else if (type === "unsubscribe_fail") {
        unsubscribe_fail(data.topic);
    } else if (type === "publish_success") {
        publish_success(data.topic, data.payload, data.qos);
    } else if (type === "publish_fail") {
        publish_fail(data.topic, data.payload, data.qos);
    } else if (type === "message_received") {
        message_received(data);
    } else if (type === "print_event") {
        print_event(data);
    }
}

```

### Router Alcaldía

Con el siguiente código se configura lo básico que permite el funcionamiento y correcto ruteo hacía el exterior de la red WLAN de la alcadía.

```c
enable
configure terminal
interface g 0/0
ip address 200.1.1.1 255.255.255.252
no shutdown
exit
interface g 0/1
ip address 192.168.25.1 255.255.255.0
no shutdown
exit
ip dhcp pool lan
network 192.168.25.0 255.255.255.0
default-router 192.168.25.1
exit
router rip
version 2
network 192.168.25.0
network 200.1.1.0
end
write memory
```

### Access Point Alcaldía

En el port 1 debe decir SSID `WLAN_ALCADIA` y el WPA2-PSK `IOT_MARTIN_NICOLAS`

## Internet

### Cloud de internet

En la pestaña de Configuración, el la sección de cable, se debe elegir las interfaces de comunicación, que para este caso fue de Coaxial a Ethernet.

### Modem

No necesita configuración alguna, solo conectar por coazial al Cloud y por Ethernet al router.

## Oficina Remota

### Router Oficina
```c
enable
configure terminal
interface g 0/0
ip address 200.1.1.2 255.255.255.252
no shutdown
exit
interface g 0/1
ip address 192.168.0.1 255.255.255.0
no shutdown
exit
ip dhcp pool lan
network 192.168.0.0 255.255.255.0
default-router 192.168.0.1
exit
router rip
version 2
network 192.168.0.0
network 200.1.1.0
end
write memory
```

### Switch oficina
```c
enable
configure terminal
interface vlan 1
ip address 192.168.0.2 255.255.255.0
no shutdown
exit
interface range fastEthernet 0/1-10
switchport mode access
switchport access vlan 1
exit
ip default-gateway 192.168.0.1
end
write memory
```

### Access Point

En el port 1 debe decir SSID `WLAN_OFI` y el WPA2-PSK `OFICINA123`

### SmartPhone, Laptop y PC Administrativa

De manera similar a como se hizo para la red WLAN de la alcaldía, se debe reemplazar en el `main.py` de cada disósitivo

```c
// mantener la llamada original para pedir el estado al SBC
guiEvent("state", JSON.stringify({}));

// --- Variables globales para dashboard ---
var chartsCreated = false;                     // indica si ya se creó el dashboard en DOM
var historyData = {                            // historiales por variable
    lluvia: [],
    water: [],
    tilt: [],
    vibration: []
};
var MAX_POINTS = 20;                           // cuantos puntos conservar por gráfico

// --- Document ready: manejadores originales (connect/subscribe/publish) ---
$(document).ready(function() {
    // Boton Connect
    $("#btnConnect").on("click", function() {
        if ($("#btnConnect").text() == "Connect") {
            var broker_address = $("#inputBrokerAddress").val();
            var username = $("#inputUsername").val();
            var password = $("#inputPassword").val();
            
            if (!is_valid_address(broker_address)) {
                $("#msgConnection").removeClass("text-success").addClass("text-warning");
                $("#msgConnection").text("Error: invalid broker address.");
            } else if (!username && password) {
                $("#msgConnection").removeClass("text-success").addClass("text-warning");
                $("#msgConnection").text("Error: username cannot be empty while password is non-empty.");
            } else {
                guiEvent("connect", JSON.stringify({"broker_address": broker_address, "username": username, "password": password}));
            }
        } else {
            guiEvent("disconnect", JSON.stringify({}));
        }
    });
    
    // Boton Subscribe
    $("#btnSubscribe").on("click", function() {
        var topic = $("#inputSubscribeTopic").val();
        
        if (!topic) {
            $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgSubscribeTopic").text("Error: topic cannot be empty.");
        } else if (topic.indexOf("$") === 0) {
            $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgSubscribeTopic").text("Error: topic cannot start with $.");
        } else if ((topic.indexOf("#") > -1) && (topic.slice(-2) !== "/#")) {
            $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgSubscribeTopic").text("Error: multi-level wildcard must be at the end of the topic.");
        } else {
            guiEvent("subscribe", JSON.stringify({"topic": $("#inputSubscribeTopic").val()}));
        }
    });
    
    // Boton Unsubscribe
    $("#btnUnsubscribe").on("click", function() {
        var topic = $("#selectUnsubscribeTopic").val();
        
        if (!topic) {
            $("#msgUnsubscribeTopic").removeClass("text-success").addClass("text-warning");
            $("#msgUnsubscribeTopic").text("Error: no topic selected.");
        } else {
            guiEvent("unsubscribe", JSON.stringify({"topic": $("#selectUnsubscribeTopic").val()}));
        }
    });
    
    // Control QoS (original)
    $("#inputQoS").keydown(function(e) {
        var input = $("#inputQoS")[0];
        var val = $("#inputQoS").val();
        
        if (!val && e.which !== 48 && e.which !== 49 && e.which !== 50) {
            e.preventDefault();
        } else if (val && !is_text_selected(input) && e.which !== 8) {
            e.preventDefault();
        } else if (val && is_text_selected(input) && e.which !== 8 && e.which !== 48 && e.which !== 49 && e.which !== 50) {
            e.preventDefault();
        }
    });

    // Publish original
    $("#btnPublish").on("click", function() {
        var topic = $("#inputPublishTopic").val();
        var qos = $("#inputQoS").val();
        
        if (!qos) {
            qos = "0";
        }
        
        if (topic && (topic.indexOf("#") === -1) && (topic.indexOf("+") === -1)) {
            guiEvent("publish", JSON.stringify({"topic": topic, "payload": $("#inputPublishPayload").val(), "qos": qos}));
        } else if (topic === "") {
            $("#msgPublish").removeClass("text-success").addClass("text-warning");
            $("#msgPublish").text("Error: topic cannot be empty.");
        } else if ((topic.indexOf("#") !== -1) || (topic.indexOf("+") !== -1)) {
            $("#msgPublish").removeClass("text-success").addClass("text-warning");
            $("#msgPublish").text("Error: topic cannot contain wildcard characters.");
        }
    });
});

// --- Funciones auxiliares originales (is_valid_address/is_text_selected) ---
function is_valid_address(addr) {
    return /^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$|^\s*((([0-9A-Fa-f]{1,4}:){7}([0-9A-Fa-f]{1,4}|:))|(([0-9A-Fa-f]{1,4}:){6}(:[0-9A-Fa-f]{1,4}|((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3})|:))|(([0-9A-Fa-f]{1,4}:){5}(((:[0-9A-Fa-f]{1,4}){1,2})|:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3})|:))|(([0-9A-Fa-f]{1,4}:){4}(((:[0-9A-Fa-f]{1,4}){1,3})|((:[0-9A-Fa-f]{1,4})?:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){3}(((:[0-9A-Fa-f]{1,4}){1,4})|((:[0-9A-Fa-f]{1,4}){0,2}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){2}(((:[0-9A-Fa-f]{1,4}){1,5})|((:[0-9A-Fa-f]{1,4}){0,3}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(([0-9A-Fa-f]{1,4}:){1}(((:[0-9A-Fa-f]{1,4}){1,6})|((:[0-9A-Fa-f]{1,4}){0,4}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:))|(:(((:[0-9A-Fa-f]{1,4}){1,7})|((:[0-9A-Fa-f]{1,4}){0,5}:((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}))|:)))(%.+)?\s*$/.test(addr);
}

function is_text_selected(input) {
    if (typeof input.selectionStart === "number") {
        return input.selectionStart === 0 && input.selectionEnd === input.value.length;
    } else if (typeof document.selection !== "undefined") {
        input.focus();
        return document.selection.createRange().text === input.value;
    }
}

// --- funciones de UI (estado conectado/desconectado etc) se mantienen exactamente como estaban ---
function state(bConnected, broker_address, username, password, subscriptions, messages, events) {
    if (bConnected) {
        connected(broker_address, username, password, subscriptions, messages);
    }
    
    $.each(events, function(key, value) {
        $("#eventLogPanelBody").append("<samp class=\"event\"></samp><br>");
        $(".event").last().text(JSON.stringify(value));
    });
}

function connected(broker_address, username, password, subscriptions, messages) {
    $("#inputBrokerAddress").prop("readonly", true).val(broker_address);
    $("#inputUsername").prop("readonly", true).val(username);
    $("#inputPassword").prop("readonly", true).val(password);
    $("#btnConnect").removeClass("btn-success").addClass("btn-danger").text("Disconnect");
    $("#msgConnection").text("");
    $("#subscriptionsPanel").removeClass("collapse");
    
    $.each(subscriptions, function(key, value) {
        $("#selectUnsubscribeTopic").append($("<option></option>").attr("value", value).text(value));
    });
    
    $("#publishPanel").removeClass("collapse");
    $("#messagesPanel").removeClass("collapse");

    $.each(messages, function(key, value) {
        $("#messagesPanelBody").append("<samp class=\"message\"></samp><br>");
        $(".message").last().text(JSON.stringify(value));
    });
}

function server_unavailable() {
    $("#msgConnection").removeClass("text-success").addClass("text-warning");
    $("#msgConnection").text("Error: connection refused, server unavailable.");
}

function unauthorized() {
    $("#msgConnection").removeClass("text-success").addClass("text-warning");
    $("#msgConnection").text("Error: connection refused, not authorized.");
}

function disconnected() {
    $("#inputBrokerAddress").prop("readonly", false);
    $("#inputUsername").prop("readonly", false);
    $("#inputPassword").prop("readonly", false);
    $("#btnConnect").removeClass("btn-danger").addClass("btn-success").text("Connect");
    $("#msgConnection").text("");
    $("#subscriptionsPanel").addClass("collapse");
    $("#inputSubscribeTopic").val("");
    $("#msgSubscribeTopic").text("");
    $("#selectUnsubscribeTopic").empty();
    $("#msgUnsubscribeTopic").text("");
    $("#publishPanel").addClass("collapse");
    $("#inputPublishTopic").val("");
    $("#inputPublishPayload").val("");
    $("#msgPublish").text("");
    $("#messagesPanel").addClass("collapse");
    $("#messagesPanelBody").html("");
}

function subscribe_success(topic) {
    $("#selectUnsubscribeTopic").append($("<option></option>").attr("value", topic).text(topic));
    $("#msgSubscribeTopic").removeClass("text-warning").addClass("text-success");
    $("#msgSubscribeTopic").text("Success: subscribed to " + topic + ".");
}

function subscribe_fail(topic) {
    $("#msgSubscribeTopic").removeClass("text-success").addClass("text-warning");
    $("#msgSubscribeTopic").text("Error: already subscribed to " + topic + ".");
}

function unsubscribe_success(topic) {
    $("#selectUnsubscribeTopic option[value='" + topic + "']").remove();
    $("#msgUnsubscribeTopic").removeClass("text-warning").addClass("text-success");
    $("#msgUnsubscribeTopic").text("Success: unsubscribed from " + topic + ".");
}

function unsubscribe_fail(topic) {
    $("#msgUnsubscribeTopic").removeClass("text-success").addClass("text-warning");
    $("#msgUnsubscribeTopic").text("Error: already unsubscribed from " + topic + ".");
}

function publish_success(topic, payload, qos) {
    $("#msgPublish").removeClass("text-warning").addClass("text-success");
    $("#msgPublish").text("Success: published " + payload + " to " + topic + " with QoS " + qos + ".");
}

function publish_fail(topic, payload, qos) {
    $("#msgPublish").removeClass("text-success").addClass("text-warning");
    $("#msgPublish").text("Error: could not publish " + payload + " to " + topic + " with QoS " + qos + ".");
}

// --- NUEVAS funciones: crear dashboard dinamicamente y actualizarlo ---

// --- Funciones para dashboard ---

// Crear DOM para el dashboard (tiles, progressbars y canvas)
function createDashboardUI() {
    if (chartsCreated) return;
    chartsCreated = true;

    var card = $("<div></div>").addClass("card bg-secondary text-white mb-3").attr("id","dashboardCard");
    var header = $("<div></div>").addClass("card-header").text("Dashboard (live)");
    var body = $("<div></div>").addClass("card-body");
    
    var rowTiles = $("<div></div>").addClass("row mb-2");

    var tileL = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileL.append("<div class='card bg-dark text-white p-2'><div class='h6'>Lluvia</div><div id='val_lluvia' class='h4'>--</div><div class='progress'><div id='bar_lluvia' class='progress-bar' role='progressbar'></div></div></div>");
    rowTiles.append(tileL);

    var tileW = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileW.append("<div class='card bg-dark text-white p-2'><div class='h6'>Water</div><div id='val_water' class='h4'>--</div><div class='progress'><div id='bar_water' class='progress-bar' role='progressbar'></div></div></div>");
    rowTiles.append(tileW);

    var tileT = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileT.append("<div class='card bg-dark text-white p-2'><div class='h6'>Tilt</div><div id='val_tilt' class='h4'>--</div><canvas id='spark_tilt'></canvas></div>");
    rowTiles.append(tileT);

    var tileV = $("<div></div>").addClass("col-6 col-md-3 mb-2");
    tileV.append("<div class='card bg-dark text-white p-2'><div class='h6'>Vibration</div><div id='val_vib' class='h4'>--</div><canvas id='spark_vib'></canvas></div>");
    rowTiles.append(tileV);

    var rowSparks = $("<div></div>").addClass("row");
    var sparkL = $("<div></div>").addClass("col-6 mb-2").append("<div class='card bg-dark text-white p-2'><div class='h6'>Lluvia (hist)</div><canvas id='spark_lluvia'></canvas></div>");
    var sparkW = $("<div></div>").addClass("col-6 mb-2").append("<div class='card bg-dark text-white p-2'><div class='h6'>Water (hist)</div><canvas id='spark_water'></canvas></div>");
    rowSparks.append(sparkL).append(sparkW);

    var riskDiv = $("<div></div>").addClass("mt-2 mb-3").attr("id","riskDiv").html("<span class='badge badge-warning'>Riesgo: --</span>");

    body.append(riskDiv);
    body.append(rowTiles);
    body.append(rowSparks);
    card.append(header).append(body);

    // insertar ANTES de los mensajes
    $("#messagesPanel").before(card);
}

// Dibujar sparkline con ejes y escala fija
function drawSparkline(canvasId, arr, color, yMin=0, yMax=100) {
    var canvas = document.getElementById(canvasId);
    if (!canvas) return;

    canvas.width = 360;
    canvas.height = 100;

    var ctx = canvas.getContext("2d");
    var w = canvas.width;
    var h = canvas.height;

    ctx.clearRect(0,0,w,h);
    ctx.fillStyle = "#1f2530";
    ctx.fillRect(0,0,w,h);

    // Ejes
    ctx.strokeStyle = "#666";
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(30, h-20);
    ctx.lineTo(w-5, h-20); // eje X
    ctx.moveTo(30, 10);
    ctx.lineTo(30, h-20);  // eje Y
    ctx.stroke();

    // Ticks Y
    ctx.fillStyle = "#aaa";
    ctx.font = "10px Arial";
    for (let i=0; i<=5; i++) {
        let yVal = yMin + (i*(yMax-yMin)/5);
        let yPix = h-20 - (i*(h-30)/5);
        ctx.fillText(yVal.toFixed(0), 2, yPix+3);
        ctx.beginPath();
        ctx.moveTo(25, yPix);
        ctx.lineTo(30, yPix);
        ctx.stroke();
    }

    if (!arr || arr.length < 2) return;

    // Escalar valores a rango fijo
    var stepX = (w-40) / (Math.max(arr.length - 1, 1));
    ctx.beginPath();
    ctx.strokeStyle = color;
    ctx.lineWidth = 2;
    ctx.lineJoin = "round";
    ctx.lineCap = "round";
    for (let i = 0; i < arr.length; i++) {
        let x = 30 + i * stepX;
        let y = h-20 - ((arr[i] - yMin) / (yMax - yMin) * (h-30));
        if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
    }
    ctx.stroke();
}



// actualiza UI del dashboard y dibuja sparklines
function updateDashboard(payload) {
    if (!payload) return;

    // crear UI si no esta
    if (!chartsCreated) createDashboardUI();

    // valores (asegurar numeros)
    var lluvia = parseFloat(payload.lluvia) || 0;
    var water = parseFloat(payload.water) || 0;
    var tilt = parseFloat(payload.tilt) || 0;
    var vibration = parseFloat(payload.vibration) || 0;
    var riesgo = payload.riesgo || "--";

    // push a historiales y recortar
    historyData.lluvia.push(lluvia);
    historyData.water.push(water);
    historyData.tilt.push(tilt);
    historyData.vibration.push(vibration);

    if (historyData.lluvia.length > MAX_POINTS) historyData.lluvia.shift();
    if (historyData.water.length > MAX_POINTS) historyData.water.shift();
    if (historyData.tilt.length > MAX_POINTS) historyData.tilt.shift();
    if (historyData.vibration.length > MAX_POINTS) historyData.vibration.shift();

    // actualizar textos
    $("#val_lluvia").text(lluvia.toFixed(2));
    $("#val_water").text(water.toFixed(2));
    $("#val_tilt").text(tilt.toFixed(2));
    $("#val_vib").text(vibration.toFixed(2));

    // progress bars: lluvia 0-100 (%), water 0-20 -> escala 0-100
    var pLluvia = Math.max(0, Math.min(100, lluvia));
    var pWater = Math.max(0, Math.min(100, (water / 20) * 100));

    $("#bar_lluvia").css("width", pLluvia + "%").text(Math.round(pLluvia) + "%");
    $("#bar_water").css("width", pWater + "%").text(Math.round(pWater) + "%");

    // riesgo badge
    var badge = $("<span></span>").addClass("badge");
    if (riesgo === "maximo") {
        badge.addClass("badge-danger").text("RIESGO MAXIMO");
    } else if (riesgo === "secundario") {
        badge.addClass("badge-warning").text("RIESGO SECUNDARIO");
    } else {
        badge.addClass("badge-success").text("NORMAL");
    }
    $("#riskDiv").empty().append(badge);

    // dibujar sparklines (colores distintos)
	drawSparkline("spark_lluvia", historyData.lluvia, "#4aa3df", 0, 100);
	drawSparkline("spark_water", historyData.water, "#00c49a", 0, 20);
	drawSparkline("spark_tilt", historyData.tilt, "#f39c12", 0, 5);
	drawSparkline("spark_vib", historyData.vibration, "#e74c3c", 0, 2);
}

// --- Reemplazo de message_received: mantiene output textual y actualiza dashboard ---
function message_received(data) {
    // seguir mostrando mensajes como antes
    $("#messagesPanelBody").append("<samp class='message'></samp><br>");
    $(".message").last().text(JSON.stringify(data));

    // parsear payload seguro (payload viene a veces como string JSON)
    var payload = null;
    try {
        if (typeof data.payload === "string") {
            payload = JSON.parse(data.payload);
        } else {
            payload = data.payload;
        }
    } catch (e) {
        // parseo doble posible (a veces viene con escapes)
        try {
            payload = JSON.parse(JSON.stringify(data.payload));
        } catch (e2) {
            console.error("No se pudo parsear payload:", e, e2, data);
            payload = null;
        }
    }

    if (payload) {
        // actualizar dashboard con los valores
        updateDashboard(payload);
    }
}

// --- el resto de funciones originales de eventos siguen iguales (print_event, update) ---
function print_event(data) {
    $("#eventLogPanelBody").append("<samp class=\"event\"></samp><br>");
    $(".event").last().text(JSON.stringify(data));
}

function update(type, args) {
    data = JSON.parse(args);
    
    if (type === "state") {
        state(data.connected, data.broker_address, data.username, data.password, data.subscriptions, data.messages, data.events);
    } else if (type === "connected") {
        connected(data.broker_address, data.username, data.password, data.subscriptions);
    } else if (type === "server_unavailable") {
        server_unavailable();
    } else if (type === "unauthorized") {
        unauthorized();
    } else if (type === "disconnected") {
        disconnected();
    } else if (type === "subscribe_success") {
        subscribe_success(data.topic);
    } else if (type === "subscribe_fail") {
        subscribe_fail(data.topic);
    } else if (type === "unsubscribe_success") {
        unsubscribe_success(data.topic);
    } else if (type === "unsubscribe_fail") {
        unsubscribe_fail(data.topic);
    } else if (type === "publish_success") {
        publish_success(data.topic, data.payload, data.qos);
    } else if (type === "publish_fail") {
        publish_fail(data.topic, data.payload, data.qos);
    } else if (type === "message_received") {
        message_received(data);
    } else if (type === "print_event") {
        print_event(data);
    }
}
```
# Funcionamiento de la red

una vez que ya todo esta configurado es hora de hacerlo funcionar, para ellos se deben realizar los siguientes pasos:
1. Abrir el MQTT Broker y verificar si en los usuarios autorizados salen registrados el usuario y contraseña. Si no es así, desde la pestaña de programación darle parar y ejecutar, y abrir la aplicación nuevamente desde el desktop.
2. Abrir uno de los dispositivos IoT, darle en la pestaña de programación darle parar y ejecutar al código.
3. Validar en el MQTT Broker si se registró un dispositivo con el nombre ESP32.
4. Desde cualquier dispositivo de los teléfonos, computadores o portátiles de la WLAN de la alcaldía o de la oficina, se puede abrir la aplicación MQTT Client y se ingresa la información.
<p align="center">
<br/>
<img width="564" height="352" alt="image" src="https://github.com/user-attachments/assets/1293f407-35f7-479e-8235-ec5b7a21b27f" />
</p>

5. Bajar y suscribirse al topic `Data` para empezar a recibir mensajes en tiempo real desde los dispositivos IoT
<p align="center">
<br/>
<img width="578" height="254" alt="image" src="https://github.com/user-attachments/assets/d6e1ac5f-9f26-4b18-840c-dc983f089bc9" />
</p>

6. Una vez hecho lo anterior, más abajo debería verse el dashaboard con los datos que esta transmiendo en tiempo real.
<p align="center">
<br/>
<img width="374" height="343" alt="image" src="https://github.com/user-attachments/assets/e96608ff-527b-4bca-a9c0-a3f4c4aa23fd" />
</p>