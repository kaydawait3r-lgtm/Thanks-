// This is our blueprint for a single block
pub struct Block {
    pub index: u32,
    pub timestamp: i64,
    pub data: String,
    pub previous_hash: String,
    pub hash: String,
    pub nonce: u32,
}

// A function to create the very first block in the chain
pub fn create_genesis_block() -> Block {
    let now = chrono::Utc::now().timestamp();
    // The "genesis" block is always the first one, at index 0
    let index = 0;
    // It has a placeholder for the previous hash since there is no block before it
    let previous_hash = String::from("0000000000000000000000000000000000000000000000000000000000000000");

    // We can put any starting message or data here
    let data = String::from("The very first block!");

    // To make it a valid block, we would generate a hash and a nonce.
    // In a real system, we would calculate this. For simplicity here, we'll use a placeholder.
    let hash = String::from("placeholder_hash");
    let nonce = 0;

    // We return our new Block
    Block {
        index,
        timestamp: now,
        data,
        previous_hash,
        hash,
        nonce,
    }
}

fn main() {
    let genesis = create_genesis_block();
    println!("Genesis Block created!");
    println!("Index: {}", genesis.index);
    println!("Data: {}", genesis.data);
}
