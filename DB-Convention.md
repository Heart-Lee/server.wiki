모든 이름은 snake_case를 사용한다.
테이블
테이블명은 단수로 사용한다.
특별한 케이스가 아니면 1:1 관계는 되도록 만들지 않는다.
프라이머리키
id: 기본값. 되도록 bigint(unsigned) auto increment 를 사용한다.
code: 임의의 값을 사용하는 경우 code를 사용한다.
uuid: uuid의 경우 허용
외래키
최소한의 데이터 무결성 및 참조 인덱스를 위해 외래키를 필수로 사용한다.
CASCADE 조건을 항상 생각한다.
기본적으로 참조되는 컬럼명은 table_id 와 같은 형식을 사용한다.
행위중심의 참조키를 사용하거나, 단일테이블에 대한 다중 참조의 경우 다음과 같이 by, for 와 같은 전치사를 사용할 수도 있다.
written_by, recorded_for
부모/자식간의 관계를 나타내는 parent_id를 사용할 수 있다.
Polymorph
ref 를 기본 morph 명으로 사용한다.
ref_type, ref_id
다중 참조인 경우 중간에 구체적인 참조 타입을 붙인다.
ref_model_type, ref_model_id
시간/날짜 컬럼
timestamp 형식을 timezone과 함께 사용한다. 날짜만 있는 경우는 date를 사용한다.
프로그램에 의해 자동으로 기록되거나 과거의 시각 같은 경우 "과거분사_at" 이름 패턴을 사용한다.
created_at, updated_at, deleted_at
사용자가 입력하는 시간은 "_on" 이름 패턴을 사용한다.
send_on, registered_on, start_on, end_on

