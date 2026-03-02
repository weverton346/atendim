import numpy as np
import pandas as pd

dados = np.array([
    [45, 30, 20, 5],
    [50, 40, 25, 6],
    [38, 25, 18, 4],
    [60, 50, 30, 8],
    [55, 45, 28, 7],
    [48, 35, 22, 5],
    [52, 42, 24, 6],
    [47, 33, 21, 5],
    [65, 55, 35, 9],
    [40, 28, 19, 4]
])

colunas = ["Pacientes", "Tempo_Espera", "Exames", "Encaminhamentos"]
df = pd.DataFrame(dados, columns=colunas)

# Cálculos das estatísticas
print("MÉDIA")
print(df.mean())
print("MEDIANA")
print(df.median())
print("MODA")
print(df.mode())# atendim
