# tareaclase-hash
graph TD
    Usuario((Usuario)) --> CU1(CU-01: Crear Alarma)
    Usuario --> CU2(CU-02: Posponer Alarma - Snooze)
    Usuario --> CU3(CU-03: Detener Alarma con Reto)
    Usuario --> CU4(CU-04: Activar Modo Vacaciones)

    CU1 -.-> |<<include>>| CU_Conf[Validar Conflictos Inteligentes]
    CU3 -.-> |<<include>>| CU_Reto[Resolver Operación Matemática]
    
