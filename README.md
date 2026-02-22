# 01-hello-simready

Implementation Franka robot pick-and-place with SimReady asset

## TODO
- scripts에 단계별 코드 구현
- docs에 단계별 개념 및 과정 설명

### Step 1: Isaac Sim install

- [Isaac Sim install](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_workstation.html) 후 빈 Stage가 정상적으로 뜨는지 확인

### Step 2: Isaac Sim basic

- Ground Plane → Cube 추가 → Rigid Body + Collision → Play로 낙하 확인

### Step 3: Adding Franka robot

- Franka robot을 Stage에 추가

### Step 4: Adding a Manipulator Robot

- Franka + DynamicCuboid로 gripper 제어, 물리 속성 부여

### Step 5: Franka Pick-and-Place

- Franka pick-and-place를 실행 
- DynamicCuboid 대신 SimReady asset으로 실행

## References

- [Isaac Sim Documentation](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/index.html)
- [OpenUSD Tutorial](https://openusd.org/release/tut_usd_tutorials.html)
- [SimReady Specification](https://docs.omniverse.nvidia.com/simready)
- [Quickstart with Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/introduction/quickstart_isaacsim.html)
- [Quickstart with a Robot](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/introduction/quickstart_index.html)
- [Adding a Manipulator Robot](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/core_api_tutorials/tutorial_core_adding_manipulator.html)
- [Franka Pick and Place Example](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/examples/manipulation_franka_pick_place.html)