Here are the tasks that need to be done in order to improve the engine.

### Swap out delay timers and if-then conditions for a State Machine
[See this article](http://gameprogrammingpatterns.com/state.html) on object-oriented State Machines in C++.

Simple put, what we're really doing in the animation delay timers is 'waiting' for the next state. As seen in the video, changing animation speed breaks this system and we lose control over how to best describe new AI. By creating a class that accepts the entity as input we restrict the AI to one state context at a time. 

```
// Move up and down until you are in the same row as the target (player). Then swing axe.
class MettaurMoveToTarget : public EntityState {
   private:
      DirectionType direction; // UP, LEFT, RIGHT, DOWN ...
   void update(Mettaur* met) {
     assert(met->GetTarget());
     if(met->GetTile().GetY() != met->GetTarget->GetY()) {
       switch(direction){
         case DirectionType::UP:
           // TODO: assert that there is a free space to move up to...
           met->SetAnimation(AnimatonType::MOB_MOVE); // set anims here and play once
           met->SetTile(met->GetTile().GetX(), met->GetTile().GetY()-1);
         break;
         ...
       }
    } else {
      // We are in line with the target. Change State.
      met->SetState(new MettaurSwingAxe()); // Mettaur::SetState(EntityState* s) { s->Init(this); }
    }

    ...
};


// Wait until a particular frame to launch attack. 
// We can also use this to track counters
class MettaurSwingAxe : public EntityState {
  public:
    void Init(Mattaur* met) {
      met->SetAnimation(AnimationType::MOB_ATTACK);
    }

    void Update(Mettaur* met) {
      if(!met->AnimationIsOver()) {
       if(met->AnimationFrameIndex() == 5) {
         Spell* attack = new Wave(DirectionType::LEFT);
         met->GetField()->Add(attack);
       } else {
         met->SetState(new MettaurIdleState());
      }
    }

    // Mettaur::Hit(int damage) { this->state->Hit(this, damage); } <- could make this a virtual void and handle default damage logic
    void Hit(Mettaur* met, int damage) {
      // Counter frame
      if(met->AnimationFrameIndex() == 4) {
        met->TakeDamage(damage*2);
        met->Stun(2); // in seconds
      }
    }
}
```

As made in the comment above Hit(), a lot of default logic can be handled in the EntityState base class and make one call to parent for things that always happen the same way like being deleted. 