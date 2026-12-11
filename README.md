> **📦 유지보수 위치**: 이 플레이북의 원본은 [pinklab-ansible](https://github.com/ssseohyeon/pinklab-ansible) 모노레포의 `rl-course/` 폴더다 (2026-12-11 통합). 이 저장소는 수업 배포용 공개 미러로, 아래 "우분투만 깔린 PC에서 바로 받기"는 그대로 사용할 수 있다.

# 강화학습 단기과정 수업 전 설치 — Ansible 자동화

`강화학습_단기과정_수업전_설치안내.pdf` 의 수동 설치 절차를 우분투 24.04 만 깔린 PC 에서
한 번에 실행한다. 문서의 순서 그대로:

| 문서 단계 | 플레이북이 하는 일 |
|---|---|
| 0. 준비물 확인 | Ubuntu 24.04 · NVIDIA 드라이버 580 이상 · 디스크 30 GB 확인. **드라이버가 없으면 580 을 설치하고 자동 재부팅** |
| 1. 저장소 받기 | apt 패키지(Python 3.11 등) 설치 후 `~/rl_shortcut` 클론 |
| 2. 설치 스크립트 | `./scripts/install.sh` 실행 (20~40분). 실패하면 문서대로 한 번 더 이어서 실행 |
| 3. 설치 확인 | `check_install.py --headless` 를 돌려 `import OK` · `physics:` 줄까지 확인 |

이미 설치가 끝난 PC 에 다시 돌려도 안전하다 (설치 단계를 건너뛴다).

## 우분투만 깔린 PC 에서 바로 받기

```bash
sudo apt install -y ansible git
git clone https://github.com/ssseohyeon/rl_shortcut_ansible.git
cd rl_shortcut_ansible && ansible-playbook playbook.yml -K
```

드라이버를 새로 설치하면 중간에 한 번 재부팅된다 → 재부팅 후 마지막 줄만 다시 실행하면
이어서 진행한다.

## 준비 (원격으로 여러 대에 설치할 때)

제어 PC(이 폴더가 있는 PC)에:

```bash
sudo apt install -y ansible sshpass
```

- **이 PC 자신에 설치**: 그대로 실행하면 된다 (inventory 기본값이 localhost).
- **원격 강의실 PC 에 설치**: 각 PC 에서 `sudo apt install -y openssh-server` 한 뒤,
  `inventory.ini` 의 주석을 참고해 IP · 계정을 나열한다.

## 실행

```bash
cd ~/rl_shortcut_ansible
ansible-playbook playbook.yml -K
```

- `-K` 는 sudo(BECOME) 비밀번호 질문 — 문서에서 sudo 비밀번호를 입력하는 부분과 같다.
  inventory 에 `ansible_become_password` 를 넣었으면 `-K` 없이 실행된다.
- 전체 20~40분 (인터넷 속도에 따라 다름). 드라이버를 새로 설치하면 중간에 한 번 재부팅한다.
- 마지막 "확인 결과" 에 `course code ... import OK` 와 `physics: 100 steps ...` 가
  나오면 그 PC 는 준비 끝이다.

### 자주 쓰는 변형

```bash
# 특정 PC 만
ansible-playbook playbook.yml -K --limit pc01

# 드라이버는 수동으로 관리하고 싶을 때 (없으면 실패하고 멈춤)
ansible-playbook playbook.yml -K -e install_nvidia_driver=false

# 실제 실행 전 어떤 작업이 돌지 확인
ansible-playbook playbook.yml -K --check
```

## 알아둘 것

- **EULA**: Isaac Sim 첫 실행 시 묻는 NVIDIA Omniverse 라이선스 동의(`Do you accept the
  EULA? → Yes`)를 `accept_nvidia_eula: true`(기본)가 자동으로 처리한다
  (`OMNI_KIT_ACCEPT_EULA=yes`). 실행하는 사람이 동의하는 것이므로, 원치 않으면
  `-e accept_nvidia_eula=false` 로 끄고 각 PC 에서 수동으로 답한다.
- **드라이버는 580 고정**: Isaac Sim 5.1 은 드라이버 580 에서 검증됐고 595 에서는
  크래시 사례가 있어, 최신이 아니라 `nvidia-driver-580-open` 을 설치한다.
- **문서의 문제 해결과 같은 방식**: 설치가 중간에 끊기면 플레이북을 그냥 다시 실행하면
  된다 (`install.sh` 가 이어서 설치). 완전히 처음부터 하려면 해당 PC 에서
  `rm -rf ~/rl_shortcut` 후 다시 실행.
- 수업 때 터미널을 새로 열면 문서대로 `cd ~/rl_shortcut && source scripts/env.sh`
  를 실행하는 것은 그대로다 (이 부분은 수업 중 매번 하는 일이라 자동화 대상이 아님).
