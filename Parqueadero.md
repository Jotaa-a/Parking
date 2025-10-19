Algoritmo ParqueaderoEscolar

    Definir tarifaCar, tarifaMot, tarifaBic, horaEntrada, horaSalida, tiempoEstadia, totalRecaudado, valorCobro, promHoras Como Real
    Definir placa, tipoVeh, placaMax Como Cadena
    Definir i, longitudPlaca, car, mot, bic, horasCobradas, totalVeh, maxHoras Como Entero
    Definir esValida Como Logico 
    Definir ultimoCaracter Como Caracter

    totalVeh <- 0
    totalRecaudado <- 0
    tiempoEstadia <- 0
    car <- 0
    mot <- 0
    bic <- 0
    promHoras <- 0
    tarifaCar <- 2500
    tarifaMot <- 1500
    tarifaBic <- 500
    maxHoras <- 0
    placaMax <- ""

    Repetir 
        Escribir "Ingrese la placa del vehículo (FIN para terminar)" 
        Leer placa
        placa <- Mayusculas(placa)
        
        Si placa <> "FIN" Entonces

            Repetir 
                esValida <- Verdadero
                i <- 0
                longitudPlaca <- Longitud(placa)
                    
                Mientras i < longitudPlaca y esValida Hacer
                    Si Subcadena(placa, i, i) = " " Entonces 
                        esValida <- Falso  
                    FinSi

                    i <- i + 1
                FinMientras
                Si NO esValida Entonces
                    Escribir "Placa inválida. No puede contener espacios."
                    Escribir "Ingrese la placa nuevamente:"
                    Leer placa
                FinSi
            Hasta Que esValida

                        
            Si placa = "" o placa = "SIN PLACA"
                tipoVeh <- "Bici"
                bic <- bic + 1                
            Sino
                ultimoCaracter <- Subcadena(placa, longitud(placa), longitud(placa))

                Si ultimoCaracter >= "0" y ultimoCaracter <= "9" Entonces
                    tipoVeh <- "Carro"
                    car <- car + 1
                SiNo 
                    tipoVeh <- "Moto" 
                    mot <- mot + 1
                FinSi
            FinSi

            
            Escribir "Hora de ingreso" 
            Leer horaEntrada

            Mientras horaEntrada < 0 o horaEntrada > 24 Hacer 
                Escribir "Hora de entrada NO válida"
                Leer horaEntrada
            FinMientras
            
            Repetir
                Escribir "Hora de salida"
                Leer horaSalida
                Si horaSalida < 0 o horaSalida > 24 Entonces
                    Escribir "Hora inválida (debe estar entre 0 y 24)"
                Sino 
                    Si horaSalida <= horaEntrada Entonces
                    Escribir "Hora de salida debe ser MAYOR a la de entrada"
                    FinSi
                FinSi
            Hasta Que horaSalida > horaEntrada Y horaSalida >= 0 Y horaSalida <= 24
        
            totalVeh <- totalVeh + 1

            tiempoEstadia <- horaSalida - horaEntrada
            horasCobradas <- Trunc(tiempoEstadia)
            Si tiempoEstadia > horasCobradas Entonces
                horasCobradas <- horasCobradas + 1
            FinSi
            Si horasCobradas < 1 Entonces
                horasCobradas <- 1
            FinSi
            promHoras <- promHoras + horasCobradas
            
            Si horasCobradas > maxHoras Entonces
                maxHoras <- horasCobradas
                placaMax <- placa
            FinSi

            Si tipoVeh = "Bici" Entonces
                valorCobro <- horasCobradas * tarifaBic
                Escribir "Placa: ", placa, " | Tipo de Vehiculo: ", tipoVeh, " | Horas: ", horasCobradas, " | Cobro: ", valorCobro
            SiNo 
                Si tipoVeh = "Carro" Entonces
                    valorCobro <- horasCobradas * tarifaCar
                    Escribir "Placa: ", placa, " | Tipo de Vehiculo: ", tipoVeh, " | Horas: ", horasCobradas, " | Cobro: ", valorCobro
                SiNo 
                    Si tipoVeh = "Moto" Entonces
                        valorCobro <- horasCobradas * tarifaMot
                        Escribir "Placa: ", placa, " | Tipo de Vehiculo: ", tipoVeh, " | Horas: ", horasCobradas, " | Cobro: ", valorCobro
                    FinSi
                FinSi
            FinSi

            totalRecaudado <- totalRecaudado + valorCobro
            
        FinSi

        
    Hasta que placa = "FIN"

    Si totalVeh > 0 Entonces
        Escribir "-----------------------------------------------------------"
        Escribir "Total vehiculos atendidos: ", totalVeh, " Vehiculos"
        Escribir "Total recaudado: $", totalRecaudado
        Escribir "Promedio de horas cobradas: ", (promHoras / totalVeh)
        Escribir "Vehiculo con mayor estadia: ", placaMax, " con ", maxHoras, " horas"
        Escribir "Motos: ", mot, " | Carros: ", car, " | Bicicletas: ", bic
        Escribir "-----------------------------------------------------------"
    SiNo
        Escribir "-----------------------------------------------------------"
        Escribir "No se atendieron vehiculos" 
        Escribir "-----------------------------------------------------------"
    FinSi  
    
FinAlgoritmo
    