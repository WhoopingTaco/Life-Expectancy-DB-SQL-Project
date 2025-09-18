create database life_expectancy
use life_expectancy

-- 1. Locations table (countries & continents)
CREATE TABLE locations (
location_id INT AUTO_INCREMENT PRIMARY KEY,
location_name VARCHAR(100) NOT NULL,
location_type ENUM('Country', 'Region') NOT NULL
);

-- 2. Periods table (years)
CREATE TABLE periods (
period_id INT AUTO_INCREMENT PRIMARY KEY,
year YEAR NOT NULL
);

-- 3. Sex categories (Dim1)
CREATE TABLE sexes (
sex_id INT AUTO_INCREMENT PRIMARY KEY,
sex_name ENUM('Both sexes', 'Male', 'Female') NOT NULL
);

-- 4. Indicators (includes HALE, Life expectancy, and percentage ratio)
CREATE TABLE indicators (
indicator_id INT AUTO_INCREMENT PRIMARY KEY,
indicator_name ENUM(
'Healthy life expectancy (HALE) at birth (years)',
'Life expectancy at birth (years)',
'% of HALE in life expectancy'
) NOT NULL
);

-- 5. Measurements table (fact table)
CREATE TABLE measurements (
measurement_id BIGINT AUTO_INCREMENT PRIMARY KEY,
location_id INT NOT NULL,
period_id INT NOT NULL,
sex_id INT NOT NULL,
indicator_id INT NOT NULL,
value DECIMAL(8,2) NOT NULL,
FOREIGN KEY (location_id) REFERENCES locations(location_id),
FOREIGN KEY (period_id) REFERENCES periods(period_id),
FOREIGN KEY (sex_id) REFERENCES sexes(sex_id),
FOREIGN KEY (indicator_id) REFERENCES indicators(indicator_id),
-- Composite unique index to prevent duplicates
UNIQUE KEY uq_measurement (location_id, period_id, sex_id, indicator_id)
);

