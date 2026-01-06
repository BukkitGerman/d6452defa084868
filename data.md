-- Standorte
INSERT INTO standorte (stadt, land) VALUES 
('Berlin', 'Deutschland'), ('München', 'Deutschland'), ('Zürich', 'Schweiz'), 
('Wien', 'Österreich'), ('London', 'UK'), ('New York', 'USA');

-- Abteilungen (Marketing hat keinen Standort, London hat keine Abteilung)
INSERT INTO abteilungen (name, standort_id) VALUES 
('IT-Services', 1), ('Produktmanagement', 2), ('Sales North', 2), 
('Human Resources', 4), ('Marketing', NULL), ('Forschung & Entwicklung', 3);

-- Gehaltsstufen
INSERT INTO gehaltsstufen VALUES ('E', 0, 3500), ('D', 3501, 5000), ('C', 5001, 7000), ('B', 7001, 10000), ('A', 10001, 99999);

-- Mitarbeiter (CEO, Manager, Angestellte, Freelancer)
INSERT INTO mitarbeiter (vorname, nachname, gehalt, abteilung_id, manager_id) VALUES 
('Sarah', 'König', 12500, 1, NULL),      -- CEO
('Christian', 'Bauer', 8500, 1, 1),    -- Manager IT
('Melanie', 'Schulz', 8200, 2, 1),     -- Manager Produkt
('Kevin', 'Klausen', 4500, 1, 2),      -- IT Staff
('Julia', 'Meier', 4600, 1, 2),        -- IT Staff
('Lukas', 'Lange', 3800, 2, 3),        -- Produkt Staff
('Tanja', 'Tabelle', 3900, 3, 3),      -- Sales
('Marc', 'Maler', 3200, NULL, 2),      -- Externer (Keine Abt)
('Petra', 'Panter', 5100, 4, 1),       -- HR
('Sven', 'Vogel', 4200, 4, 9),         -- HR Staff
('Doris', 'Drucker', 9000, 6, 1),      -- R&D
('Igor', 'Input', 6000, 6, 11),        -- R&D Staff
('Xaver', 'Xylophon', 2500, NULL, NULL); -- Praktikant (Nichts zugeordnet)

-- Hardware (Viel für IT, nichts für Sales)
INSERT INTO hardware (modell, typ, besitzer_id) VALUES 
('MacBook Pro 16', 'Laptop', 1), ('iPhone 15', 'Handy', 1),
('Dell XPS 15', 'Laptop', 2), ('ThinkPad T14', 'Laptop', 4),
('iPad Pro', 'Tablet', 5), ('iPhone 14', 'Handy', 9),
('MacBook Air', 'Laptop', 11);

-- Projekte
INSERT INTO projekte (titel, budget) VALUES 
('Apollo Cloud', 500000), ('Webshop Relaunch', 120000), 
('Messe 2026', 45000), ('KI Prototyp', 850000), ('Internes Audit', 10000);

-- Mitarbeiter -> Projekte
INSERT INTO mitarbeiter_projekte VALUES 
(1,1,10), (2,1,40), (4,1,100), (5,1,100), -- Team für Apollo
(3,2,20), (6,2,80), (8,2,60),             -- Team für Webshop
(11,4,150), (12,4,200), (1,4,5);          -- Team für KI