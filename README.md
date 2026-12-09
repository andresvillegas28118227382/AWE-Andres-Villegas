# AWE-Andres-Villegas

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Interés Simple</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #eaf2f8;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .contenedor {
            background: white;
            padding: 30px;
            border-radius: 15px;
            width: 320px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.15);
            text-align: center;
        }

        h1 {
            color: #1a5276;
            font-size: 24px;
        }

        p {
            color: #555;
        }

        input {
            width: 90%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #bbb;
            border-radius: 6px;
        }

        button {
            background: #2874a6;
            color: white;
            border: none;
            padding: 12px;
            width: 100%;
            border-radius: 6px;
            cursor: pointer;
            margin-top: 12px;
        }

        button:hover {
            background: #154360;
        }

        #resultado {
            margin-top: 20px;
            color: #1a5276;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="contenedor">

        <h1>Interés Simple</h1>

        <p>Ingresa los datos para calcular tu interés.</p>

        <input type="number" id="capital"
        placeholder="Capital inicial ($)" min="0">

        <input type="number" id="tasa"
        placeholder="Tasa de interés (%)" min="0">

        <input type="number" id="tiempo"
        placeholder="Tiempo (años)" min="0">

        <button onclick="calcularInteres()">
            Calcular interés
        </button>

        <div id="resultado"></div>

    </div>

    <script>
        function calcularInteres() {

            let capital = parseFloat(
                document.getElementById("capital").value
            );

            let tasa = parseFloat(
                document.getElementById("tasa").value
            );

            let tiempo = parseFloat(
                document.getElementById("tiempo").value
            );

            if (
                isNaN(capital) || isNaN(tasa) ||
                isNaN(tiempo) ||
                capital <= 0 || tasa < 0 || tiempo < 0
            ) {
                document.getElementById("resultado").innerHTML =
                    "Por favor, ingresa valores válidos.";
                return;
            }

            // Fórmula del interés simple
            let interes = capital * (tasa / 100) * tiempo;

            // Capital final
            let total = capital + interes;

            document.getElementById("resultado").innerHTML =
                "Interés generado: $" + interes.toFixed(2) +
                "<br><br>Capital final: $" + total.toFixed(2);
        }
    </script>

</body>
</html>
