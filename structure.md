-- 1. Standorte
CREATE TABLE standorte (
    id INT PRIMARY KEY AUTO_INCREMENT,
    stadt VARCHAR(50),
    land VARCHAR(50)
);

-- 2. Abteilungen
CREATE TABLE abteilungen (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    standort_id INT,
    FOREIGN KEY (standort_id) REFERENCES standorte(id)
);

-- 3. Gehaltsstufen (Für Non-Equi Joins)
CREATE TABLE gehaltsstufen (
    stufe CHAR(1),
    min_gehalt DECIMAL(10,2),
    max_gehalt DECIMAL(10,2)
);

-- 4. Mitarbeiter (Hierarchie & Fremdschlüssel)
CREATE TABLE mitarbeiter (
    id INT PRIMARY KEY AUTO_INCREMENT,
    vorname VARCHAR(50),
    nachname VARCHAR(50),
    gehalt DECIMAL(10, 2),
    abteilung_id INT,
    manager_id INT,
    FOREIGN KEY (abteilung_id) REFERENCES abteilungen(id),
    FOREIGN KEY (manager_id) REFERENCES mitarbeiter(id)
);

-- 5. Hardware
CREATE TABLE hardware (
    id INT PRIMARY KEY AUTO_INCREMENT,
    modell VARCHAR(50),
    typ VARCHAR(20),
    besitzer_id INT,
    FOREIGN KEY (besitzer_id) REFERENCES mitarbeiter(id)
);

-- 6. Projekte
CREATE TABLE projekte (
    id INT PRIMARY KEY AUTO_INCREMENT,
    titel VARCHAR(100),
    budget DECIMAL(15,2)
);

-- 7. N:M Verknüpfung
CREATE TABLE mitarbeiter_projekte (
    mitarbeiter_id INT,
    projekt_id INT,
    stunden_geplant INT,
    PRIMARY KEY (mitarbeiter_id, projekt_id),
    FOREIGN KEY (mitarbeiter_id) REFERENCES mitarbeiter(id),
    FOREIGN KEY (projekt_id) REFERENCES projekte(id)
);