-- Table des utilisateurs
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'enterprise', 'admin')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Données pour la table users
INSERT INTO users (email, password_hash, role) VALUES
    ('john@example.com', '$2a$10$xKLBw9gqGMo4R.Rt/DNJCOU5Z5O5O5O5O5O5O5O5O5O5', 'user'),
    ('jane@example.com', '$2a$10$4m8I6eYJY1q1q1q1q1q1q1tIeNwM6Q6Q6Q6Q6Q6Q6Q6', 'user'),
    ('contact@acme.com', '$2a$10$SgzfuE91DJgGgGgGgGgGgGI7EIj50505050505050505', 'enterprise'),
    ('admin@proxideal.com', '$2a$10$jzjzjzjzjzjzjzjzjzjzjzZFZpVp1p1p1p1p1p1p1p1', 'admin');


-- Table des informations utilisateur
CREATE TABLE user_info (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL UNIQUE REFERENCES users(id),
    first_name TEXT,
    last_name TEXT,
    postal_code TEXT,
    city TEXT,
    address TEXT
);

-- Données pour la table user_info
INSERT INTO user_info (user_id, first_name, last_name, postal_code, city, address) VALUES
    (1, 'John', 'Doe', '75001', 'Paris', '1 Rue de Rivoli'),
    (2, 'Jane', 'Smith', '69002', 'Lyon', '5 Avenue des Champs Élysées'),
    (3, NULL, NULL, '75008', 'Paris', '10 Rue de la Paix'),
    (4, 'Admin', 'Proxideal', '92100', 'Boulogne-Billancourt', '2 Rue des Entrepreneurs');