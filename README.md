import numpy as np
import json

# --- Étape 2 : Création de tableaux ---
print("--- ÉTAPE 2 ---")
tableau_1d = np.array([1, 2, 3, 4, 5])
tableau_2d = np.array([[1, 2, 3], [4, 5, 6]])

zeros = np.zeros((2, 3))
ones = np.ones((3, 2))
progression = np.arange(0, 10, 2)
espace_lineaire = np.linspace(0, 1, 5)

print(f"Linspace (0 à 1 en 5 points) : {espace_lineaire}")

# --- Étape 3 : Inspection ---
print("\n--- ÉTAPE 3 ---")
print(f"Dtype : {tableau_2d.dtype}")
print(f"Shape : {tableau_2d.shape}")
print(f"Size  : {tableau_2d.size}")

# --- Étape 4 : Reshape ---
print("\n--- ÉTAPE 4 ---")
vecteur = np.arange(1, 10)  # 1 à 9
matrice_3x3 = vecteur.reshape((3, 3))
print("Matrice 3x3 issue du reshape :\n", matrice_3x3)

# --- Étape 5 : Opérations vectorisées ---
print("\n--- ÉTAPE 5 ---")
# Multiplication de tous les éléments par 10 (sans boucle for !)
matrice_fois_10 = matrice_3x3 * 10
print("Chaque élément * 10 :\n", matrice_fois_10)

# --- Étape 6 : Préparation JSON (Question 4) ---
print("\n--- ÉTAPE 6 (Export JSON) ---")
# Conversion en liste pour être compatible JSON
data_list = matrice_3x3.tolist()

# Simulation d'enregistrement JSON
json_data = json.dumps(data_list)
print(f"Données formatées pour JSON : {json_data}")

# Reconstruction du tableau après lecture JSON
import_numpy = np.array(json.loads(json_data))
print("Tableau reconstruit depuis JSON :\n", import_numpy)
