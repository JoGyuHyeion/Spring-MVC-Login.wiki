# User DB

> 회원가입 & 로그인에 관련된 테이블



    CREATE TABLE `user_info` (
       `SEQ` INT(11) NOT NULL AUTO_INCREMENT,
       `MBER_ID` VARCHAR(50) NOT NULL,
       `MBER_NM` VARCHAR(30) NULL DEFAULT NULL,
       `PASSWORD` VARCHAR(2000) NULL DEFAULT NULL,
       `PHONE_NUMBER` VARCHAR(20) NULL DEFAULT NULL,
       `USE_YN` VARCHAR(10) NULL DEFAULT NULL,
       `REG_DATE` DATETIME NULL DEFAULT NULL,
       PRIMARY KEY (`SEQ`),
       UNIQUE INDEX `MBER_ID` (`MBER_ID`)
    )
    COLLATE='utf8_general_ci'
    ENGINE=InnoDB
    AUTO_INCREMENT=64
    ;
    
    



# Password Reset DB

> Password 초기화와 관련된 테이블



    CREATE TABLE `user_reset_history` (
       `user_hist_id` INT(11) NOT NULL AUTO_INCREMENT COMMENT '사용자 비밀번호 초기화 이력 아이디' COLLATE 'utf8_unicode_ci',
       `mber_id` VARCHAR(50) NULL DEFAULT NULL COMMENT '사용자 아이디' COLLATE 'utf8_unicode_ci',
       `authkey` VARCHAR(100) NULL DEFAULT NULL COMMENT '인증 해시코드' COLLATE 'utf8_unicode_ci',
       `auth_yn` VARCHAR(1) NULL DEFAULT 'N' COMMENT '초기화 여부' COLLATE 'utf8_unicode_ci',
       `reg_date` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
       PRIMARY KEY (`user_hist_id`)
    )
    COMMENT='사용자 패스워드 초기화 이력'
    COLLATE='utf8_unicode_ci'
    ENGINE=InnoDB
    AUTO_INCREMENT=50
    ;





# Social Login DB

> Social Login과 관련된 테이블



    CREATE TABLE `tb_social_mapping` (
       `SEQ` INT(11) NOT NULL AUTO_INCREMENT COMMENT '기본키',
       `USER_SEQ` INT(11) NULL DEFAULT NULL COMMENT '유저테이블과연결할외래키',
       `SOCIAL_SYNC_ID` VARCHAR(50) NULL DEFAULT NULL COMMENT '소셜아이디',
       `SOCIAL_SYNC_STAT_CD` VARCHAR(10) NULL DEFAULT NULL COMMENT '소셜연동여부',
       `SOCIAL_SYNC_TOKEN_KEY` VARCHAR(200) NULL DEFAULT NULL COMMENT '토큰키',
       `FIRST_SYNC_DATE` DATE NULL DEFAULT NULL COMMENT '최초연동일자',
       `LAST_SYNC_DATE` DATE NULL DEFAULT NULL COMMENT '마지막연동해제일자',
       `REG_ID` VARCHAR(50) NULL DEFAULT NULL COMMENT '등록아이디',
       `REG_DATE` DATE NULL DEFAULT NULL COMMENT '등록일자',
       `MOD_ID` VARCHAR(50) NULL DEFAULT NULL COMMENT '변경아이디',
       `MOD_DATE` DATE NULL DEFAULT NULL COMMENT '변경일자',
       `CH_ID` VARCHAR(50) NULL DEFAULT NULL COMMENT '채널아이디',
       PRIMARY KEY (`SEQ`)
    )
    COLLATE='utf8_general_ci'
    ENGINE=InnoDB
    AUTO_INCREMENT=15
    ;


