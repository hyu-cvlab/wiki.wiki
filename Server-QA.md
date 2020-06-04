서버를 사용하면서 발생하는 문제와 해결방법에 대해 기술합니다.

- 시스템 로그(SEL) 가득참
    - **증상**: 전원 단추 옆 LED가 주황색으로 표시, 부팅시 System Log가 가득찼다고 알림
    - **해결**: 
        - BIOS에서 SEL 제거
        - Linux CLI에서 `sudo ipmitool sel clear`
    - **발생**:
        - 2020-06-04 (해결)