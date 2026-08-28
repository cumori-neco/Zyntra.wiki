# Description
A Note is an Timeline Object that can be interacted by the player. It can contain judgements and also execute actions when it's been hit or missed. Just like the Timeline Object, you can create one by inheriting it.

# Variables
`public bool IsProceed` - Has the Note been hit or not.

`public double TimeTillProceed` - Time left until being proceed, counted in milliseconds.

# Functions
`public virtual void UpdateRemainTime(double currentTime)` - Update `TimeTillProceed` to the correct value according to time.

`public virtual void Hit()` - Hit the Note.

`public virtual void Miss()` - Execute actions when the Note is missed.

# Usage
`Note(double desiredTime)` - Place a Note on the `desiredTime`.

`Note()` - Like the one above but need to enter the data with a big bracket by hand. **Not recommended for use**, this was kept mostly for early test code and may be deprecated and removed in the future.