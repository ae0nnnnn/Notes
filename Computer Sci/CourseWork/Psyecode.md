2## Input Manager

```
Game:GetService(UIS) --> UIS
Game:GetService(RS).Events.RemoteEvent --> RemoteEvent
require(Game:GetService(RS).Modules.SomeActionModule) --> Module
222
//Server actions such as Combat
UIS.OnKeyPress:Connect(function(keycode)
	if keycode == actionKeycode then
		RemoteEvent:FireServer(action)
	end 
)


// Client actions such as movement
UIS.OnKeyPress:Connect(function(keycode)
	if keycode == actionKeycode then
		Module.Start(parrams)
	end 
)
22222222
// this Pattern is then reapted for evey action in the game
```


2

## State Machine 

```
class StateMachine 
	private States 
	private Current 
	private TimeInState 
	private object 
	
	public procedure new (states, Initial, obj)
		if states[Initial] = nil then
			print("Invalid State has been passed as the Initial State- Aborting")
		endif
		States = states
		Current = Initial 
		TimeInState = 0
		Object = obj
		
		Start = states[Initial]
		
		if Start then
			Start.Enter(obj)
		endif 
	endprocedure
	
	public function GetState()
		return Current 
	endfunction 
	
	public procedure TransitonTo(nextState)
		currentDef = States[Current]
		
		if currentDef and currentDef.Exit
			currentDef.Exit(obj)
		endif 	
		
		prev = Current 
		Current = nextState
		TimeInState = 0
		
		print("[StateMachine] " + prev + " -> " + nextState)
		
		local nextDef = States[nextState]
		
		if nextDef = nil then
			print("Invalid State has been passed as the next State - Aborting")
		endif
		
		if nextDef.Enter then
			nextDef.Enter(object)
		end 
		
	endprocedure 
	
	public procedure Update(DeltaT)
		TimeInState = TimeInState + DeltaT
		Def = States[Current]
		
		if Def = nil or Def.Update = nil then 
			print("No Update for State" + Def) 
		endif
		NextState = Def.Update(obj,DeltaT)
		
		if NexState and NextState ~= Current then 
			TransitonTo(nextState)
		endif 
	endprocedure 		
endclass
```





## Helpful Module Snippet 1


```
Module procedure DamageDealer(char,damage)
	hum = char.Humanoid
	if not char or not hum return end  // End the function early if there no player char or humanoid
	if DealDamage(hum,damage) then 
		Ragdoll(char,calcDownTime(char))
		SetAttribute(char, Downed, True)
		delay(calcDownTime(char)
		SetAttribute(char, Downed, False)
	end
endprocedure
```


```
// ChangeWeapon Procedure
Module procedure changeWeapon(plr,char,torso)
	if not char or not plr or not torso then return end
	ResetCombatCharAttributes(char)
	
	currentWeapon = char:GetAttribute("CurrentWeapon")
	WeaponModel = CreateWeaponModel(currentWeapon)
	
	WeldWeaponToChar(WeaponModel,plr,torso)
	
	Module.CheckAttr(char)
	
	AnimKiller(char,plr)
	
	EquipDebounce[plr] = false
	
endprocedure

```



```
// Foward Checker function

Module function CheckFront(char,enemyChar)
	if not char or not enemyChar return nil end
	if char:IsFacing(EnemyChar) then 
		return true 
	else 
		return false
	end
endfunction
```



```
// Backwards Checker function

Module function CheckBehindchar,enemyChar)
	if not char or not enemyChar return nil end
	if not char:IsFacing(EnemyChar) then 
		return true 
	else 
		return false
	end
endfunction
```


```
// Reset Mobility Procedure

Module procedure ResetMobility(char)
	hum = char.Humanoid
	if not char or not hum then return end 
	SpeedModule = Game:GetService(RS):Require(SpeedModule)
	SprintFlag = char:GetAttribute("Sprinting")
	
	hum.WalkSpeed  = SpeedModule.MovmentSpeed(SprintFlag) 
	hum.JumpHeight = SpeedModule.JumpSpeed()
endprocedure

```


## Blocking Module

```
// HyprParry Landed Function

module function HyprParryLanded(char,echar,npc)
	identifer = GetPlrFromChar(eChar) or npc
	if char or not eChar then return end 
	Result  = "hitLanded"
	
	EHRP, HRP = GetHummanoidRootParts(Echar, char)
	
	if not EHRP or not HRP then return end
	
	local ECurrentWeapon = echar:GetAttribute("CurrentWeapon)
	SuccessfulHypr[identifer] = true 
	
	ClearParryState(eChar)
	
	FireVFX_Event("CombatEffects","HyprParry", char, eChar)
	
	Tag = newInstance("ObjectValue")
	Tag.Parent = Echar
	Tag.Name = "RevengeTarget"
	Tage.Value = char
	
	TurnOffAutoRotate(Echar.Humanoid, char.Humanoid)
	AnchorParts(HRP,EHRP)
	
	SetAttributes("Stunned", "Iframes",true, char,eChar)
	
	DisOffset = CFrame.new(0,0,-3.5)
	Rot = CFrame.Angles(0, math.rad(180),0)
	
	HRP.CFrame = EHRP.CFrame * DistOffset * Rot
	
	PlayRecoverAnim(Echar)
	PlayStaggerAnim(char)
	SoundsModule.PlaySound("Hypr")
	
	Result = "Hypr"
	return Result
endfunction
```



```
// ParryLanded function

module function ParryLanded(char, eChar, hitpos, npc)
	AP_WINDOW = 0.3
	identifer = GetPlrFromChar(eChar) or npc
	result  = "HitLanded"
	SucessfulParry[identifer] = true 
	if identifer then
		Combat_Data.APFrames[identifer] = tick() + AP_WINDOW
	end
	
	if ParryAnims[identifier] then
		ParryAnims[identifier]:Stop()
	end 
	
	ClearParryState(eChar,npc)
	
	RefundPosture(Echar)
	PunsishPosture(Char)
	CombatTagService.Tag(eChar,char)
	
	FireVFX_Event("CombatEffects","Parry", hitpos, 3)
	
	if not SkillINfo[GetCharIntent(Char)].ParryInterupt then
		AnimKiller(char.Humanoid)
		PlayGotParriedAnim(char)
	end 
	
	PlayParryLandedAnim(Echar)
	
	
	Result = "Parried"
	Return Result
endfunction
```


```
// AP (Auto Parry) frames Landed


module function APParrying(char, eChar, hitPos, npc)
	ChainWindow = 0.18
	identifer = players:GetPlayer(eChar) or npc
	if not identifer then return end
	Result = "HitLanded"
	if not AP_Table[identifer] then
		Combat_Data.APFrames[identifer] = tick() + ChainWindow 
	end 
	
	if ParryAnims[identifer] then
		ParryAnims[identifer]:Stop()
	end 
	
	attackerplr = players:GetPlayer(char)
	FireVFX_Event("CombatEffects","Parry", hitPos, 3)
	FireVFX_Event("CombatEffects","CamShake",plr, hitpos, 3)
	
	Result = "Parried"
	return Result
	
endfunction 
```

```
// DodgeLanded Function

module function DodgeLanded(char, eChar)
	if not char or not eChar then return "Missed" end 
	dir = GetAttribute(echar,"CurrentMoveKey")
	if dir == "None" or dir == nil then
		SpotDodgeLand()
	else
		plr = Players:GetPlayer(eChar)
		FireMovementEvent(plr, "DodgeLanded")
	end
enfunction
```

```
module function DodgeLanded(char, eChar)
	if not char or not eChar then return "Missed" end 
	
	CurrentWeapon = GetAttribute(eChar,"CurrentWeapon")
	dir = GetAttribute(echar,"CurrentMoveKey")
	if dir == "None" or dir == nil then
		SpotDodgeLand()
	else
		plr = Players:GetPlayer(eChar)
		FireMovementEvent(plr, "DodgeLanded")
	end
	
	PassiveManager.DodgeLanded(eChar,char)
enfunction
```


```
// Stance Break/ Block Break function


module procedure GuardBreak(char)
	FireVFX_Event("Guardbreak", hitpos, 3)
	CombatModule.StopAnims(char.Humanoid)
	LoadAnimation(WeaponsAnimFolder[GetAttribute(char, "CurrentWeapon")].BlockBreak):Play()
	
	SoundsModule.PlaySound("GB")
	
	SetAttribute(char, "Blocking", 0)
	SetAttribute(char, "IsBlocking", false)
	IntentModule.SetIntent(char, nil, "None")
	StunModule.Stun(char.Humanoid,1.35,0,0,true,nil,"GB")
endprocedure
```


```
// Block Start

module procedure ActivateBlocking()
	hum = char.Humanoid
	plr = Players:GetPlayer(char)
	Indentifer = plr or npc 
	
	SoundsModule.PlaySound("BlockStart")
	
	BlockingAnims[Indentifer] = LoadAnimation(WeaponsAnimFolder[GetAttribute(char,"CurrentWeapon")].BlockStart)
	:Play()
	
	SetAttribute(char, "IsBlocking",true)
	IntentModule.SetIntent(char, npc, "Block")
	
	if plr then
		FireMovementEvent(plr, "ForceAction", "StopSprint")
	else
		Helpful.ApplyGlobalMult(char, "Block")
	end
endprocedure 
```


```
// BLock Kill

module procedure DeactivateBlocking(char,npc)
	plr = Players:GetPlayer(char)
	Indentifer = plr or npc
	SoundsModule.PlaySound("BlockStop")
	BlockingAnims[Indentifer]:Stop()
	SetAttribute(char, "IsBlocking",false)
	SetAttribute(char, "LastStopTime", tick())
	IntentModule.SetIntent(char, npc, "None")
	
	if not plr then
		Helpful.RemoveGlobalMult(char, "Block")
	end
	RestMobility(char)
endprocedure
```


## Parry Module 

```
// Clean up function
module procedure CleanupForPlayer(identifier)
	ParryCD.Hypr[identifier] = nil
	ParryCD.Reg[identifier] = nil
endprocedure
```

```
// Clear Parry State
module Procedure ClearParryState(char,npc)
	identifier = Players:GetPlayerFromCharacter(char) or npc
	if ParryAnims[identifier] then ParryAnims[identifier]:Stop() end 
	SetAttribute(char,"Parrying", false)
	SetAttribute(char,"Stunned", false)
	SetAttribute(char,"Stunned", false)
	
	ParryCD.Reg[identifier] = nil
	ParryCD.Hypr[identifier] = nil
end
```

```
// Parry Start

module procedure ParryAttempt(char,npc)
	Identifer = players:GetPlayer(char) or npc
	hum = char.Humanoid 
	currentWeap = GetAttribute(char,"CurrentWeapon")
	WeaponModel = FindFirstChild(char,currentWeap)
	BlinkColour = Color3.new(0.980392, 0.572549, 0.003922),
	
	regLock = 1.2
	hyprLock = 1.325
	
	if ParryCD.Reg[Identifer] and tick() - ParryCD.Reg[Identifer] < regLock then return end 
	if GetAttribute(char,"Parrying") or GetAttribute(char,"HyprParry") then return end 
	
	  if HelpfullModule.CheckForAttributes(char, true, true, false, true, true, true, true) then return end
	  
	  SetAttribute(char,"Parrying", true)
	  SetAttribute(char,"Stunned", true)
	  
	  hum.JumpHeight = 0
	  
	  ParryAnims[Identifer] = hum:LoadAnimation(WeaponsAnimFolder[currentWeap].Blocking.TryParry):Play()
	  
	  IntentService.SetIntent(char, npc, "Parry")
	  
	  
	  
	  if not ParryCD.Hypr[Identifer] or tick() - ParryCD.Hypr[Identifer] > hyprLock then
		   SetAttribute(char,"HyprParry", true)
		   VFXEvent("HighlightBlink", WeDaponModel, 0.1, 0,1, BlinkColour)  
	end 
	
	Marker = ParryAnims[Identifer]:ConnectMarker()
	
	if marker = "HyprParryOver" then
		SetAttribute(char,"HyprParry", false)
		ParryCD.Hypr[Identifer] = tick()
	end
	
	if marker = "ParryOver" then
		SetAttribute(char,"Parrying", false)
		ParryCD.Reg[Identifer] = tick()
	end
	
	ParryAnims[Identifer].Ended:Connect(function()
		IntentService.SetIntent(char, npc, "None")
		
		// Kill early in success
		
		if HyprSucess[Identifer] then 
			ClearParryState(char,npc)
		end
		
		if Success[Identifer] then
			ClearParryState(char,npc)
		end 
		
		// if noone of the above fired it means that they have to wait for stun
		 ClearParryState(char,npc)
		
	end)
	
endprocedure 
```


## Dodge Module 

```
module procedure Dodge(MovementObj)
	if not MovementObj or not MovementObj.char then
        return
    end
    
    char = MovementObj.char
    HRP = FindFirstChild(char, "HumanoidRootPart")
    hum = FindFirstChild(char, "Humanoid")
    IsServer = RunService:IsServer()
    
    if not HRP or not hum then return end 
    
    if DodgeCoolDowns[MovementObj] and tick() - DodgeCoolDowns[MovementObj] < MovementData.Data.DodgeCoolDown then return end 
    
    if Helpful.CheckForAttributes(char, true, true, true, true, false, true, true, false) then 
	    return 
    end
    
    dashdir, HeldDir = Get3DMovement(MovementObj)
    isAir = MovementObj.States.IsInAir
    AirDir =  ResolveWASDToAir(char,HeldDir) // Returns Vector3
    
    
    if dashdir == vector3.zero and airdir == vector3.zero and isAir then
	    return
	end 
	
	FlowManager.OnDodgeStart(MovementObj)
	MovementObj.IsActing.Dodging = true
	SetIntent(char, "Dodge")
	
	//HeldDir resolves to2
	
	PlayDodgeAnim(char,HeldDir)
	
	att = FindFirstChild("DodgeAtt","DodgeAtt")
	
	if not att then
		att = Instance.new("Attachment")
		att.Parent = HRP
		att.Name = "DodgeAtt"
	end
	
	lv = Instance.new("LinearVelocity", HRP)
	lv.Name = "DashForce"
	lv.Attachment0 = att
	lv.MaxForce = math.huge
	
	walkspeed = SpeedMods.GetMovementSpeed(char,"walkSpeed", "Walk")
	totalDur = 0.45
	
	
	if not IsServer then 
		MovementObj:ServerResquest("Dodge")
	end
	
	GravCounter = vector3.zero
	launchdir = vector3.zero
	
	if isAir then 
		launchdir = AirDir.Unit 
		
	elseif dashdir.Magnitude > 0 then
		lauchdir = dashdir.Unit 
	end
	
	
	lv.VectorVelocity = launchDir * peak * GravCounter
	
	StartT = tick()
	conn = Runservice.Heartbeat:Connect(function(dt)
		if not lv or not lv.Parent then  
			if conn then conn:Disconnect() end
			// there is no point continuing if the lv and HRP are nil
			return
		end 
		
		t = tick() - StartT
		
		if t >= totalDur then
			if conn then conn:Disconnect() end 
			return 
		end
		
		MovementObj.InfoTable.Dodge._CurveConn = conn
		
		
		if not isServer then
			MovementObj:BarTween({Action = "Dodge"})
		end
		
		
		procedure stop (reason)
			if not MovementObj.IsActing.Dodging and not lv then return end 
			
			conn = MovementObj.InfoTable.Dodge._CurveConn
			
			if conn then
				conn:Disconnect()
				 MovementObj.InfoTable.Dodge._CurveConn = nil
			end
			
			StopDodgeAnim(char)
			
			lv:Destroy()
			
			
		endprocedure
		
		MovementObj.IsActing.Dodging = false
		
		FlowManager.OnDodgeEnd(MovementObj)
		
		if not isServer then
			MovementObj:BarTweenStop({Action = "Dodge"})
		end
		
		DodgeCoolDowns[MovementObj] = tick()
		
	endprocedure
	
	MovementObj.InfoTable.Dodge.Stop = Stop
    
	
    delayTask(totalDur, stop)
    
endprocedure
```


```
module procedure DodgeCancel(MovementObj)
	if not MovementObj or not MovementObj.IsActing.Dodging then return end
	
	isServer = RunService:isServer()
	cooldownT = tick()
	
	if CancelCoolDown[MovementObj] and (cooldownT -CancelCoolDown[MovementObj] < 0.12) then return end
	
	char = MovementObj.char
	hum = FindFirstChild(char, "Humanoid")
	CurrentWeapon = GetAttribute(char,"CurrentWeapon")
	DodgeCancelAnim = LoadCancelAnim(hum)
	
	MovementObj.InfoTable.Dodge.Stop("Cancel")
	
	DodgeCancelAnim:Play()
	CancelCoolDown[MovmentObj] = cooldownT
	
	DodgeCoolowns[MovementObj] = 0
	
	if not isServer then
		MovementObj:ServerRequest("DodgeCancel")
	end
endprocedure 
```




## NPC Module 

```
class NPC 
	public FirstName = ""
	public LastName = ""
	public Diffculty = ""
	public MobType = ""
	public Character = nil
	public Element = nil 
	public MovementObj = nil 
	public Brain = nil 
	public Talents = {}
	public Skills = {}
	public drops = {}
	public Intent = "None"
	public AIObject = nil 
	public S
	
	
	public procedure new (NpcName, char)
		NPCinfo = NPC_Dict.getStats(NpcName)
		
		if not NPCinfo then return nil end 
		
		MobType = NPCinfo.MobType
		Difficuly = NPCinfo.Difficulty
		
		if char == nil then 
			Character = CreateModel(NpcName, Difficuly, MobType)
		else
			 Character = char
		end 
		
		if Character = nil  then 
			print("There is no character for the npc - Aborting")
		end
		
		MovementObj = Movement.new(self) // please not that self refers to the npc that is being created 
		
		TempBrain = BrainTemplate:Clone()
		TempBrain.Parent = Character
		Brain = TempBrain
		
		for Stat, Value in (NPCinfo.STAT_POINTS) do 
			SetAttribute(Character, Stat, Value)
		end 
		
		
		InitliazeState(self)
		
		Element = require(NPCinfo.Element).new(self)
		
	endprocedure 
	
	
	public function GetNpcFromCharacter(char)
		return self 
	endfunction
	
	
	public procedure Destroy()
		if Element and Element.Destory then
			Element:Destory()
		end
		
		Character:Destory()
		
		for thing, Table in (CombatData) do 
			if type(v) == "{}" or "table" then
				table.remove(v, table.find(v, self))
			end
		end 
	endprocedrue 
	
	
	public procedure CancelAttack()
		CombatHelper.CancelAttack(self.Character, self)
	endprocedure 
	
	
	public procedure Equip()
		EquipModule.EquipWeapon(self.Character, self)
	endprocedure 
	
	public procedure UnEquip()
		EquipModule.EquipWeapon(self.Character, self)
	endprocedure 
	
	public procedure Idle()
		if Combat_Datat.IdleAnims[self] and    Combat_Data.IdleAnims[self].IsPlaying then return end
		
		local hum = Character.Humanoid
		local CurrentWeapon = Character:GetAttribute("CurrentWeapon")
		Combat_Data.IdleAnims[self] = LoadIdle(hum):Play()
	endprocedure 
	
	
	public procedure Attack()
		ComabtHelper.Attack(Character, self)
	endprocedure 
	
	public procedure Block()
		if self.Character:GetAttribute("IsTransforming") then
			return
		end
		if HelpfullModule.CheckForAttributes(self.Character, true, true, true, nil, true, false, true, nil) then
			
		return
	end
		BlockModule.ActivateBlocking(self.Character, self)
	endprocedure 
	
	public procedure UnBlock()Character
		if self.Character:GetAttribute("IsTransforming") then
			return
		end
		if HelpfullModule.CheckForAttributes(self.Character, true, true, true, nil, true, false, true, nil) then
		return
		end
		BlockModule.DeactivateBlocking(self.Character, self)
	endprocedure
	
	public procedure Dodge()
		DodgeModule.Dodge(MovementObj)
	endprocedure 
	
	
	public procedure Parry()
		if HelpfullModule.CheckForAttributes(self.Character, true, true, true, true, true, true, true, true) then
		return
		end
		ParryModule.ParryAttempt(self.Character, self)
	endprocedure 
	
	
	public procedure ProgressPhase()
		if not Element or not Character then return end 
		
		if GetAttribute(Character, "Mode2") then return end 
		
		if not GetAttribute(Character, "Mode1") then
			ModeModule.Mode1(self)
		else
			ModeModule.Mode2(self)
		end
	endprocedure 	
	
	
	
	
	
	
	
	
endclass
```




## PLR Module 

```
class PLR
	public IsReady 
	public HasMoved
	public Highlight 
	public Player 
	public Data
	public GlobalData
	public FirstName
	public LastName
	public Character
	public CurrentSlot
	public HairColor
	public Element 
	public Intent
	public Stats = {
		VIT,
		END,
		STR,
		SPT,
		DEX,
		AGL,
		WPN,
	}
	
	public procedure new (player, slot)
		IsReady = false,
		HasMoved = false,
		Highlight = nil,
		Player = Player,
		Data = nil,
	    FirstName = "",
		LastName = "",
		Character = Player.Character,
		CurrentSlot = Slot,
		HairColor = Color3.new(),
		Element = nil,
		MovementObj = nil,
		Intent = "None",
		Stats = {
			VIT = 0,
			END = 0,
			STR = 0,
			SPT = 0,
			DEX = 0,
			AGL = 0,
			WPN = 0,
		},
		
		profile = nil 
		
		while true do 
			profile = DataManager.Profiles[player]
			if profile then break end 
			task.wait()
		end
		
		MovementObj = Movement.new(player)
		Data = profile.Data[Slot]
		GlobalData = profile.Data.GENERAL
		
		if Character.Parent ~= Workspace.Characters then
			Character.Parent = Workspace.Characters
		end
		
		HRP = FindFirstChild(Character, "HumanoidRootPart")
		
		while MovementObj.IsReady = false do 
			task.wait(0.01)
		end
		
		LastLocation = GetLastLocation(self, Data)
		
		HRP.CFrame = LastLocation
		
		Highlight = Instance.new("Highlight")
		Highlight.Parent = Character
		Highlight.FillColor = Color3.new(0, 1, 0)
		Highlight.FillTransparency = 0.5
		Highlight.OutlineTransparency = 1
		Highlight.Name = "InitializeHighlight"
		
		Character:SetAttribute("CurrentSlot", Slot)
		HairColor = Color3.new(
			Data.Appearance.Hair_Colour.Red,
			Data.Appearance.Hair_Colour.Green,
			Data.Appearance.Hair_Colour.Blue
		)
		
		local Target = Data.Target
		
		if target and target ~= "..." then
			Element = require(Target)
		end
		
		LoadCharacterAppearance(self)
		SetupStats(self)
		SetupStates(self)
		
		if Element and Element.Innate then
			Element:Innate(Character)
		end
		
		CollsionSetter(Character)
		
		Torso = FindFirstChild(Character, "Torso")
		HelpfullModule.ChangeWeapon(self.Player, self.Character, Torso)
		
		playertoPLR[Player] = self
		self.IsReady = true 
	endprocedure 
	
	
	public procedure Cleanup()
		if not Player then return end 
		
		
		if Element and Element.Destory then
			Element:Destory(Character)
		end
		
		MovementObj:Destory()
		CombatData.ClearForPlayer(Player)
		CombatHelper.CleanupForPlayer(Player)
		ModeModule.CleanupForPlayer(Player)
		ParryModule.CleanupForPlayer(Player)
		SkillMasterController.CleanupForPlayer(Player)
		CooldownManager.ClearForPlayer(Player)
		playertoPLR[self.Player] = nil
	endprocedure
	
	
	public procedure Destory()
		HRP = FindFirstChild(Character, "HumanoidRootPart")
		LastCframe = {HRP.CFrame:GetComponets()}
		Data.Lastlocation = Lastcframe
		Cleanup()
		Character:Destory()
		
		table.clear(self)
		table.freeze(self)
	endprocedure
	
	
	public function GetPLRfromPlayer(player)
		if playertoPLR[player] then
			return playertoPLR[player]
		else
			
		return nil
		end
	end
	
	
	
	function FirstMovement()
		HasMoved = true
		char = Character
		SetAttribute(char, "Iframes", false) 
		local hl = Highlight
		if hl and hl.Parent then
			hl:Destroy()
			self.Highlight = nil
		end
	end
endclass 
```


## Movement Obj
## CombatHelper 


## HitService