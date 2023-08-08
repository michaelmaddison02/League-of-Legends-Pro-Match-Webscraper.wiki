The databases used in this project contain data about teams, individual players, and the champions such players would play. I created an ERD focused on teams and players which will serve as a base for my preliminary predictive model. 

<img width="527" alt="Screenshot 2023-08-08 at 12 19 20 AM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/ecb8820d-84da-431f-95d7-a1caf1c0893d">

This design will give access to key predictive aspects -- such as player and team kills, deaths, win rates, etc. To make even better predictions, one would need to access and analyze individual match data, which is not readily available in database-friendly formats.

The following code/pseudocode will be used to build the database:

`-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
-- -----------------------------------------------------
-- Schema esports
-- -----------------------------------------------------
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`teams`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`teams` (
  `team_name` VARCHAR(45) NOT NULL,
  `team_wins` INT NULL,
  `team_losses` INT NULL,
  `team_games_played` INT NULL,
  `team_kills` INT NULL,
  `team_deaths` INT NULL,
  `team_combined_kills_per_min` INT NULL,
  PRIMARY KEY (`team_name`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`players`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`players` (
  `player_name` VARCHAR(45) NOT NULL,
  `team_name` VARCHAR(45) NOT NULL,
  `player_position` VARCHAR(45) NULL,
  `player_kills` INT NULL,
  `player_deaths` INT NULL,
  `player_assists` INT NULL,
  PRIMARY KEY (`player_name`),
  INDEX `team_name_idx` (`team_name` ASC) VISIBLE,
  CONSTRAINT `team_name`
    FOREIGN KEY (`team_name`)
    REFERENCES `mydb`.`teams` (`team_name`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `mydb`.`player_share`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`player_share` (
  `player_name` VARCHAR(45) NOT NULL,
  `player_kill_share` DECIMAL(3,1) NULL,
  `player_death_share` DECIMAL(3,1) NULL,
  `player_gold_diff_by_10` INT NULL,
  `player_xp_diff_by_10` INT NULL,
  PRIMARY KEY (`player_name`),
  CONSTRAINT `player_name`
    FOREIGN KEY (`player_name`)
    REFERENCES `mydb`.`players` (`player_name`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
`