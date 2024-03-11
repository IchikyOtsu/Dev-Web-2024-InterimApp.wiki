```
-- Création de la table Entreprise
CREATE TABLE Entreprise (
  ID_entreprise SERIAL PRIMARY KEY,
  Nom_entreprise VARCHAR(255) NOT NULL
);

-- Création de la table Annonces
CREATE TABLE Annonces (
  ID_annonce SERIAL PRIMARY KEY,
  ID_entreprise INT NOT NULL,
  Titre VARCHAR(255) NOT NULL,
  Periode VARCHAR(255),
  Description TEXT,
  Tarif NUMERIC,
  FOREIGN KEY (ID_entreprise) REFERENCES Entreprise(ID_entreprise)
);

-- Création de la table Candidats
CREATE TABLE Candidats (
  ID_candidats SERIAL PRIMARY KEY,
  Nom VARCHAR(255) NOT NULL,
  Prenom VARCHAR(255) NOT NULL
);

-- Création de la table Profils_Candidats
CREATE TABLE Profils_Candidats (
  ID_Profil SERIAL PRIMARY KEY,
  ID_Candidat INT NOT NULL,
  CV TEXT,
  Competences TEXT,
  Documents_necessaires TEXT,
  Photo TEXT,
  FOREIGN KEY (ID_Candidat) REFERENCES Candidats(ID_candidats)
);

-- Création de la table Postulations
CREATE TABLE Postulations (
  ID_postulation SERIAL PRIMARY KEY,
  ID_candidat INT NOT NULL,
  ID_annonce INT NOT NULL,
  Etat_postulation VARCHAR(255),
  FOREIGN KEY (ID_candidat) REFERENCES Candidats(ID_candidats),
  FOREIGN KEY (ID_annonce) REFERENCES Annonces(ID_annonce)
);

-- Création de la table Contrats
CREATE TABLE Contrats (
  ID_contrat SERIAL PRIMARY KEY,
  ID_entreprise INT NOT NULL,
  ID_candidat INT NOT NULL,
  Etat_contrat VARCHAR(255),
  Contenu TEXT,
  Date_signature DATE,
  FOREIGN KEY (ID_entreprise) REFERENCES Entreprise(ID_entreprise),
  FOREIGN KEY (ID_candidat) REFERENCES Candidats(ID_candidats)
);

-- Création de la table Notifications
CREATE TABLE Notifications (
  ID_notification SERIAL PRIMARY KEY,
  ID_destinataire INT NOT NULL,
  Type_notification VARCHAR(255) NOT NULL,
  Contenu TEXT NOT NULL,
  Date DATE NOT NULL
  -- Ici, vous devez préciser à quelle table ID_destinataire fait référence.
  -- Par exemple, si c'est l'ID de Candidats:
  -- FOREIGN KEY (ID_destinataire) REFERENCES Candidats(ID_candidats)
  -- ou si c'est l'ID d'Entreprise:
  -- FOREIGN KEY (ID_destinataire) REFERENCES Entreprise(ID_entreprise)
);
```