x = input("Phrase : ")
c = 0
d = 0

for k in x:
    c = c + 1        

print("Nombre de caractères :", c)

chaineascii = []

e = 0 

while d != c:
    ord(x[d])
    chaineascii.append(ord(x[d]))
    d = d + 1
print("Chaine ASCII : ", chaineascii)

e = 0
liste_ialphabet = []

for char in x:
    if char.islower():
        chaineascii[e] = chaineascii[e] - 96
        
        liste_ialphabet.append(chaineascii[e])
        e = e + 1
    elif char.isupper():
        chaineascii[e] = chaineascii[e] - 64
        
        liste_ialphabet.append(chaineascii[e])
        e = e + 1
    else:
        liste_ialphabet.append(chaineascii[e])
        e = e + 1
    
e = 0
print("indices de l'alphabet : ", liste_ialphabet)

message = ""


f = 0


while f < len(liste_ialphabet):
    if liste_ialphabet[f] == 32:
        message = message + "_"
    
    elif 0 <= liste_ialphabet[f] <= 26:
        message = message + str(liste_ialphabet[f]) + " "
    
    elif liste_ialphabet[f] in [33, 44, 46, 63]:
        message = message + chr(liste_ialphabet[f]) + " "

    else:
        message = message + chr(liste_ialphabet[f]) + " "
        
    f = f + 1

print("message codé :", message)
input("Appuyer sur entrer pour ...*ciao*")

    


