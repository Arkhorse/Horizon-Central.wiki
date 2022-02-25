```mermaid
graph TD;
    Fallout4.esm-->DLCRobot.esm;
    DLCRobot.esm-->DLCworkshop01.esm;
    DLCworkshop01.esm-->DLCCoast.esm;
    DLCCoast.esm-->DLCworkshop02.esm;
    DLCworkshop02.esm-->DLCworkshop03.esm;
    DLCworkshop03.esm-->DLCNukaWorld.esm;
    DLCNukaWorld.esm-->Your Mod Masters;
    Your Mod Masters-->Architect.esm;
    Architect.esm-->Your Mods;
    Your Mods-->Z_Horizon.esp;
    Z_Horizon.esp-->Z_Horizon_DLC_All.esp;
    Z_Horizon_DLC_All.esp-->Z_Horizon_Diff_.esp;
    Z_Horizon_Diff_.esp-->Z_Horizon_Diff_Novice.esp;
    Z_Horizon_Diff_.esp-->Z_Horizon_Diff_Wanderer.esp;
    Z_Horizon_Diff_.esp-->Z_Horizon_Diff_Cuttthroat.esp.esp
    Z_Horizon_Diff_.esp-->Z_Horizon_Diff_Veteran.esp;
    Z_Horizon_Diff_.esp-->Z_Horizon_Diff_Outcast.esp;
    Z_Horizon_DLC_All.esp-->Z_Horizon_Desolation.esp;
    Z_Horizon_DLC_All.esp-->Z_Horizon_Mode_Scavenger.esp;
``