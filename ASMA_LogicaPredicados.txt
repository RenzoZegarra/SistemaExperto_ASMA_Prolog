% Base de conocimientos

% -----------------------------
% INFORMACIÓN DEL PACIENTE (dinámica)
% -----------------------------
:- dynamic sintoma/1.
:- dynamic historial/1.
:- dynamic alergia/1.
:- dynamic prueba/2.
:- dynamic feedback/1.

% -----------------------------
% SÍNTOMAS POSIBLES
% -----------------------------
sintoma_base(tos).
sintoma_base(sibilancias).
sintoma_base(dificultad_respirar).
sintoma_base(opresion_pecho).
sintoma_base(fatiga).
sintoma_base(tos_nocturna).


% -----------------------------
% HISTORIAL MÉDICO
% -----------------------------
historial_base(asma_familiar).
historial_base(alergias).
historial_base(tabaquismo).
historial_base(exposicion_contaminacion).

% -----------------------------
% PRUEBAS DE LABORATORIO
% -----------------------------
prueba_base(espirometria).
prueba_base(oximetria).
prueba_base(test_alergias).

% -----------------------------
% ENFERMEDADES
% -----------------------------
enfermedad(asma).
enfermedad(bronquitis).
enfermedad(resfriado).

% -----------------------------
% TRATAMIENTOS
% -----------------------------
tratamiento(asma, broncodilatador).
tratamiento(asma, corticosteroide).
tratamiento(asma, evitar_alergenos).

tratamiento(bronquitis, antibiotico).
tratamiento(resfriado, reposo).

% -----------------------------
% CONTRAINDICACIONES
% -----------------------------
contraindicacion(broncodilatador, alergia_medicamento).


% REGLAS DE DIAGNOSTICO


% -----------------------------
% DIAGNÓSTICO DE ASMA
% -----------------------------
diagnostico(asma) :-
    sintoma(tos),
    sintoma(sibilancias),
    sintoma(dificultad_respirar).

diagnostico(asma) :-
    sintoma(opresion_pecho),
    sintoma(tos_nocturna),
    historial(asma_familiar).

% -----------------------------
% DIAGNÓSTICO DE BRONQUITIS
% -----------------------------
diagnostico(bronquitis) :-
    sintoma(tos),
    sintoma(fatiga),
    historial(tabaquismo).

% -----------------------------
% DIAGNÓSTICO DE RESFRIADO
% -----------------------------
diagnostico(resfriado) :-
    sintoma(tos),
    sintoma(fatiga).


% REGLAS CON PRUEBAS DE LABORATORIO

% Si la espirometría es baja → asma
diagnostico(asma) :-
    prueba(espirometria, baja).

% Si oximetría es baja → problema respiratorio
problema_respiratorio :-
    prueba(oximetria, baja).


% REGLAS CON HISTORIAL Y AJUSTE

riesgo_alto(asma) :-
    historial(asma_familiar),
    historial(alergias).


% REGLAS DE TRATAMIENTO


recomendar_tratamiento(T) :-
    diagnostico(D),
    tratamiento(D, T),
    \+ contraindicado(T).

% Verifica contraindicaciones
contraindicado(T) :-
    alergia(A),
    contraindicacion(T, A).


% INTERFAZ DE USUARIO


iniciar :-
    limpiar,
    preguntar_sintomas,
    preguntar_historial,
    preguntar_alergias,
    preguntar_pruebas,
    evaluar.

limpiar :-
    retractall(sintoma(_)),
    retractall(historial(_)),
    retractall(alergia(_)),
    retractall(prueba(_, _)).

% -----------------------------
% PREGUNTAS
% -----------------------------
preguntar_sintomas :-
    preguntar(tos),
    preguntar(sibilancias),
    preguntar(dificultad_respirar),
    preguntar(opresion_pecho),
    preguntar(tos_nocturna),
    preguntar(fatiga).

preguntar_historial :-
    preguntar_hist(asma_familiar),
    preguntar_hist(alergias),
    preguntar_hist(tabaquismo).

preguntar_alergias :-
    preguntar_alergia(alergia_medicamento).

preguntar_pruebas :-
    preguntar_prueba(espirometria),
    preguntar_prueba(oximetria).

% -----------------------------
% FUNCIONES AUXILIARES
% -----------------------------
preguntar(S) :-
    write('Tiene '), write(S), write('? (si/no): '),
    read(R),
    (R == si -> assert(sintoma(S)); true).

preguntar_hist(H) :-
    write('Historial de '), write(H), write('? (si/no): '),
    read(R),
    (R == si -> assert(historial(H)); true).

preguntar_alergia(A) :-
    write('Alergia a '), write(A), write('? (si/no): '),
    read(R),
    (R == si -> assert(alergia(A)); true).

preguntar_prueba(P) :-
    write('Resultado de '), write(P), write(' (normal/baja): '),
    read(R),
    assert(prueba(P, R)).


% MOTOR DE INFERENCIA

evaluar :-
    diagnostico(D),
    write('Diagnostico posible: '), write(D), nl,
    mostrar_tratamiento.

evaluar :-
    write('No se pudo determinar un diagnostico claro.'), nl.

mostrar_tratamiento :-
    recomendar_tratamiento(T),
    write('Tratamiento recomendado: '), write(T), nl,
    fail.

mostrar_tratamiento.
