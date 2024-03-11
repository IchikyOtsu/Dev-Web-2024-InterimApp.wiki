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




-- Insertion de données dans la table Entreprise
INSERT INTO Entreprise (Nom_entreprise) VALUES ('Proxideal SA');

-- Insertion de données dans la table Annonces
INSERT INTO Annonces (ID_entreprise, Titre, Periode, Description, Tarif) VALUES 
(1, 'Developpeur Full Stack', '3 mois', 'Développement d''une application web complète', 4500.00),
(1, 'Data Analyst', '6 mois', 'Analyse de grandes quantités de données', 5000.00);

-- Insertion de données dans la table Candidats
INSERT INTO Candidats (Nom, Prenom) VALUES 
('Dupont', 'Jean'),
('Durand', 'Marie');

-- Insertion de données dans la table Profils_Candidats
INSERT INTO Profils_Candidats (ID_Candidat, CV, Competences, Documents_necessaires, Photo) VALUES 
(1, 'CV de Jean Dupont', 'Python, SQL, JavaScript', 'Diplome, Lettre de motivation', 'photo_jean.jpg'),
(2, 'CV de Marie Durand', 'R, Python, Tableau', 'Diplome, Lettre de recommandation', 'photo_marie.jpg');

-- Insertion de données dans la table Postulations
INSERT INTO Postulations (ID_candidat, ID_annonce, Etat_postulation) VALUES 
(1, 1, 'En attente'),
(2, 2, 'Acceptée');

-- Insertion de données dans la table Contrats
INSERT INTO Contrats (ID_entreprise, ID_candidat, Etat_contrat, Contenu, Date_signature) VALUES 
(1, 1, 'Signé', 'Contenu du contrat pour Jean Dupont', '2023-07-01'),
(1, 2, 'Signé', 'Contenu du contrat pour Marie Durand', '2023-08-01');

-- Insertion de données dans la table Notifications
-- Supposons que l'ID_destinataire fait référence à l'ID d'un Candidat
INSERT INTO Notifications (ID_destinataire, Type_notification, Contenu, Date) VALUES 
(1, 'Alerte', 'Votre entretien est prévu demain à 10h.', '2023-07-01'),
(2, 'Rappel', 'N''oubliez pas de signer votre contrat.', '2023-08-01');


```